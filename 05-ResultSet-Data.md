# 05 - ResultSet dan Pengolahan Data

## Apa itu ResultSet?

**ResultSet** adalah object yang berisi hasil dari query SELECT. Bisa dibayangkan seperti tabel hasil query yang bisa kita baca baris per baris.

## Cara Kerja ResultSet

```
Cursor → [Sebelum baris pertama]
         ↓
      [Baris 1]  ← rs.next() pertama
      [Baris 2]  ← rs.next() kedua
      [Baris 3]  ← rs.next() ketiga
         ↓
      [Setelah baris terakhir]
```

**Cursor** = pointer yang menunjuk ke baris aktif

## Mendapatkan ResultSet

```java
String sql = "SELECT * FROM mahasiswa";
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery(sql);  // ← ResultSet
```

## Membaca Data dari ResultSet

### Dengan while Loop

```java
while (rs.next()) {  // Pindah ke baris berikutnya
    // Ambil data dari baris saat ini
    int id = rs.getInt("id");
    String nim = rs.getString("nim");
    String nama = rs.getString("nama");
    double ipk = rs.getDouble("ipk");

    System.out.println(id + " - " + nim + " - " + nama + " - " + ipk);
}
```

**Cara kerja `rs.next()`:**
- Return `true` jika ada baris berikutnya
- Return `false` jika sudah di akhir
- Pindahkan cursor ke baris berikutnya

### Dengan Index (Alternatif)

```java
while (rs.next()) {
    int id = rs.getInt(1);        // Kolom pertama
    String nim = rs.getString(2);  // Kolom kedua
    String nama = rs.getString(3); // Kolom ketiga
    double ipk = rs.getDouble(4);  // Kolom keempat
}
```

**⚠️ Catatan:**
- Index dimulai dari **1** (bukan 0)
- Lebih aman pakai nama kolom daripada index

## Get Methods Berdasarkan Tipe Data

| SQL Type | Java Type | Method |
|----------|-----------|--------|
| INT, INTEGER | int | `getInt("kolom")` |
| BIGINT | long | `getLong("kolom")` |
| VARCHAR, TEXT | String | `getString("kolom")` |
| DOUBLE, DECIMAL | double | `getDouble("kolom")` |
| FLOAT | float | `getFloat("kolom")` |
| BOOLEAN | boolean | `getBoolean("kolom")` |
| DATE | java.sql.Date | `getDate("kolom")` |
| TIME | java.sql.Time | `getTime("kolom")` |
| DATETIME, TIMESTAMP | java.sql.Timestamp | `getTimestamp("kolom")` |

### Contoh Lengkap

```java
String sql = "SELECT id, nim, nama, ipk, tanggal_lahir FROM mahasiswa";
ResultSet rs = stmt.executeQuery(sql);

while (rs.next()) {
    int id = rs.getInt("id");
    String nim = rs.getString("nim");
    String nama = rs.getString("nama");
    double ipk = rs.getDouble("ipk");
    java.sql.Date tanggalLahir = rs.getDate("tanggal_lahir");

    System.out.println("ID: " + id);
    System.out.println("NIM: " + nim);
    System.out.println("Nama: " + nama);
    System.out.println("IPK: " + ipk);
    System.out.println("Tanggal Lahir: " + tanggalLahir);
    System.out.println("---");
}
```

## Cek Null Value

```java
while (rs.next()) {
    String jurusan = rs.getString("jurusan");

    // Cek jika null
    if (rs.wasNull()) {
        System.out.println("Jurusan: (tidak ada)");
    } else {
        System.out.println("Jurusan: " + jurusan);
    }
}
```

**Atau:**

```java
String jurusan = rs.getString("jurusan");
if (jurusan == null) {
    jurusan = "(tidak diketahui)";
}
```

## Menghitung Jumlah Baris

### Cara 1: COUNT(*)

```java
String sql = "SELECT COUNT(*) as total FROM mahasiswa";
ResultSet rs = stmt.executeQuery(sql);

if (rs.next()) {
    int total = rs.getInt("total");
    System.out.println("Total mahasiswa: " + total);
}
```

### Cara 2: Hitung Manual (Tidak Efisien)

```java
int count = 0;
while (rs.next()) {
    count++;
}
System.out.println("Total: " + count);
```

## Metadata ResultSet

Informasi tentang struktur hasil query:

```java
ResultSet rs = stmt.executeQuery("SELECT * FROM mahasiswa");

// Get metadata
ResultSetMetaData metaData = rs.getMetaData();

// Jumlah kolom
int columnCount = metaData.getColumnCount();
System.out.println("Jumlah kolom: " + columnCount);

// Informasi setiap kolom
for (int i = 1; i <= columnCount; i++) {
    String columnName = metaData.getColumnName(i);
    String columnType = metaData.getColumnTypeName(i);
    int columnSize = metaData.getColumnDisplaySize(i);

    System.out.println("Kolom " + i + ": " + columnName +
                       " (" + columnType + ", " + columnSize + ")");
}
```

**Output contoh:**
```
Jumlah kolom: 5
Kolom 1: id (INT, 11)
Kolom 2: nim (VARCHAR, 20)
Kolom 3: nama (VARCHAR, 100)
Kolom 4: jurusan (VARCHAR, 50)
Kolom 5: ipk (DOUBLE, 22)
```

## Menampilkan Data dalam Tabel

```java
public static void tampilkanTabel() {
    String sql = "SELECT nim, nama, jurusan, ipk FROM mahasiswa";

    try (Connection conn = DatabaseHelper.getConnection();
         Statement stmt = conn.createStatement();
         ResultSet rs = stmt.executeQuery(sql)) {

        // Header tabel
        System.out.println("=".repeat(80));
        System.out.printf("%-15s %-25s %-20s %-10s\n", "NIM", "NAMA", "JURUSAN", "IPK");
        System.out.println("=".repeat(80));

        // Data
        while (rs.next()) {
            System.out.printf("%-15s %-25s %-20s %-10.2f\n",
                rs.getString("nim"),
                rs.getString("nama"),
                rs.getString("jurusan"),
                rs.getDouble("ipk")
            );
        }

        System.out.println("=".repeat(80));

    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

**Output:**
```
================================================================================
NIM             NAMA                      JURUSAN              IPK
================================================================================
C111100001      Andi Wijaya               Informatika          3.75
C111100002      Budi Santoso              Sistem Informasi     3.50
C111100003      Citra Dewi                Teknik Komputer      3.90
================================================================================
```

## Menyimpan ResultSet ke Collection

### Ke ArrayList

```java
import java.util.ArrayList;
import java.util.HashMap;

public static ArrayList<HashMap<String, Object>> getSemuaMahasiswa() {
    ArrayList<HashMap<String, Object>> dataList = new ArrayList<>();
    String sql = "SELECT * FROM mahasiswa";

    try (Connection conn = DatabaseHelper.getConnection();
         Statement stmt = conn.createStatement();
         ResultSet rs = stmt.executeQuery(sql)) {

        while (rs.next()) {
            HashMap<String, Object> row = new HashMap<>();
            row.put("id", rs.getInt("id"));
            row.put("nim", rs.getString("nim"));
            row.put("nama", rs.getString("nama"));
            row.put("jurusan", rs.getString("jurusan"));
            row.put("ipk", rs.getDouble("ipk"));

            dataList.add(row);
        }

    } catch (SQLException e) {
        e.printStackTrace();
    }

    return dataList;
}
```

**Penggunaan:**
```java
ArrayList<HashMap<String, Object>> mahasiswaList = getSemuaMahasiswa();

for (HashMap<String, Object> mhs : mahasiswaList) {
    System.out.println("Nama: " + mhs.get("nama"));
    System.out.println("IPK: " + mhs.get("ipk"));
    System.out.println("---");
}
```

## Single vs Multiple Results

### Single Result (Ekspektasi 1 baris)

```java
String sql = "SELECT * FROM mahasiswa WHERE nim = ?";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setString(1, "C111100001");

ResultSet rs = ps.executeQuery();

if (rs.next()) {  // Pakai if, bukan while
    String nama = rs.getString("nama");
    System.out.println("Nama: " + nama);
} else {
    System.out.println("Data tidak ditemukan");
}
```

### Multiple Results (Ekspektasi banyak baris)

```java
String sql = "SELECT * FROM mahasiswa WHERE jurusan = ?";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setString(1, "Informatika");

ResultSet rs = ps.executeQuery();

while (rs.next()) {  // Pakai while
    System.out.println(rs.getString("nama"));
}
```

## Scrollable ResultSet (Advanced)

By default, ResultSet hanya bisa maju (forward-only). Untuk navigasi bebas:

```java
// Buat scrollable ResultSet
Statement stmt = conn.createStatement(
    ResultSet.TYPE_SCROLL_INSENSITIVE,
    ResultSet.CONCUR_READ_ONLY
);

ResultSet rs = stmt.executeQuery("SELECT * FROM mahasiswa");

// Navigasi bebas
rs.next();           // Maju 1 baris
rs.previous();       // Mundur 1 baris
rs.first();          // Ke baris pertama
rs.last();           // Ke baris terakhir
rs.absolute(5);      // Ke baris ke-5
rs.relative(2);      // Maju 2 baris dari posisi saat ini

// Cek posisi
boolean isFirst = rs.isFirst();
boolean isLast = rs.isLast();
int rowNumber = rs.getRow();  // Nomor baris saat ini
```

## Best Practices

1. ✅ **Selalu Close ResultSet**
   ```java
   try (ResultSet rs = stmt.executeQuery(sql)) {
       // Auto-close
   }
   ```

2. ✅ **Gunakan Nama Kolom, Bukan Index**
   ```java
   // Baik
   String nama = rs.getString("nama");

   // Kurang baik
   String nama = rs.getString(3);
   ```

3. ✅ **Handle Null Values**
   ```java
   String jurusan = rs.getString("jurusan");
   if (jurusan == null) {
       jurusan = "Belum ditentukan";
   }
   ```

4. ✅ **Jangan Simpan ResultSet Terlalu Lama**
   ```java
   // Buruk
   ResultSet rs = stmt.executeQuery(sql);
   // ... kode panjang ...
   rs.next();  // Koneksi sudah timeout

   // Baik
   try (ResultSet rs = stmt.executeQuery(sql)) {
       while (rs.next()) {
           // Process immediately
       }
   }
   ```

## Latihan

1. Buat method yang menampilkan semua mahasiswa dalam format tabel rapi
2. Buat method yang mencari mahasiswa berdasarkan nama (LIKE)
3. Buat method yang menghitung rata-rata IPK per jurusan
4. Buat method yang menampilkan 5 mahasiswa dengan IPK tertinggi

**Next:** [06 - DB Helper (Controller Pattern)](06-DB-Helper.md)

---

**Referensi:**
- [ResultSet](https://docs.oracle.com/javase/8/docs/api/java/sql/ResultSet.html)
- [ResultSetMetaData](https://docs.oracle.com/javase/8/docs/api/java/sql/ResultSetMetaData.html)
