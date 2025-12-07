# 03 - Statement dan PreparedStatement

## Pengenalan

Setelah berhasil koneksi ke database, langkah selanjutnya adalah menjalankan perintah SQL. Ada 2 cara utama:
1. **Statement** - untuk query sederhana/statis
2. **PreparedStatement** - untuk query dengan parameter (lebih aman)

## Statement

### Pengertian

Statement digunakan untuk menjalankan query SQL yang sederhana dan tidak berubah-ubah.

### Cara Membuat

```java
Connection conn = DatabaseHelper.getConnection();
Statement stmt = conn.createStatement();
```

### Contoh Penggunaan

#### 1. SELECT (Query)

```java
String sql = "SELECT * FROM produk";
ResultSet rs = stmt.executeQuery(sql);

while (rs.next()) {
    System.out.println(rs.getString("nama"));
    System.out.println(rs.getDouble("harga"));
}

rs.close();
stmt.close();
```

#### 2. INSERT (Update)

```java
String sql = "INSERT INTO produk (nama, harga) VALUES ('Laptop', 5000000)";
int rows = stmt.executeUpdate(sql);
System.out.println("Data ditambahkan: " + rows + " baris");

stmt.close();
```

#### 3. UPDATE

```java
String sql = "UPDATE produk SET harga = 4500000 WHERE id = 1";
int rows = stmt.executeUpdate(sql);
System.out.println("Data diubah: " + rows + " baris");
```

#### 4. DELETE

```java
String sql = "DELETE FROM produk WHERE id = 1";
int rows = stmt.executeUpdate(sql);
System.out.println("Data dihapus: " + rows + " baris");
```

### Kekurangan Statement

❌ **Rentan SQL Injection**

```java
// BERBAHAYA! Jangan lakukan ini!
String nama = txtNama.getText();  // User input: ' OR '1'='1
String sql = "SELECT * FROM users WHERE nama = '" + nama + "'";
// Query jadi: SELECT * FROM users WHERE nama = '' OR '1'='1'
// Ini akan return semua data!
```

❌ **Tidak Efisien untuk Query Berulang**

```java
// Tidak efisien
for (int i = 0; i < 100; i++) {
    String sql = "INSERT INTO produk VALUES (" + i + ", 'Produk" + i + "')";
    stmt.executeUpdate(sql);  // Di-compile 100 kali
}
```

## PreparedStatement

### Pengertian

PreparedStatement adalah Statement yang:
- Di-compile sekali, bisa dipakai berkali-kali
- Menggunakan parameter (?) untuk nilai dinamis
- **Aman dari SQL Injection**
- Lebih efisien

### Cara Membuat

```java
String sql = "INSERT INTO produk (nama, harga) VALUES (?, ?)";
PreparedStatement ps = conn.prepareStatement(sql);
```

**Tanda `?`** = placeholder untuk parameter

### Set Parameter

```java
ps.setString(1, "Laptop");      // Parameter 1 (nama)
ps.setDouble(2, 5000000);       // Parameter 2 (harga)
```

**Penting:** Index dimulai dari 1 (bukan 0)

### Contoh Penggunaan

#### 1. INSERT

```java
String sql = "INSERT INTO produk (nama, harga, stok) VALUES (?, ?, ?)";
PreparedStatement ps = conn.prepareStatement(sql);

// Set nilai parameter
ps.setString(1, "Laptop");
ps.setDouble(2, 5000000);
ps.setInt(3, 10);

// Eksekusi
int rows = ps.executeUpdate();
System.out.println("Data ditambahkan: " + rows + " baris");

ps.close();
```

#### 2. SELECT dengan WHERE

```java
String sql = "SELECT * FROM produk WHERE harga > ? AND stok > ?";
PreparedStatement ps = conn.prepareStatement(sql);

ps.setDouble(1, 1000000);  // Harga > 1 juta
ps.setInt(2, 5);           // Stok > 5

ResultSet rs = ps.executeQuery();

while (rs.next()) {
    System.out.println("Nama: " + rs.getString("nama"));
    System.out.println("Harga: " + rs.getDouble("harga"));
}

rs.close();
ps.close();
```

#### 3. UPDATE

```java
String sql = "UPDATE produk SET harga = ?, stok = ? WHERE id = ?";
PreparedStatement ps = conn.prepareStatement(sql);

ps.setDouble(1, 4500000);   // Harga baru
ps.setInt(2, 15);           // Stok baru
ps.setInt(3, 1);            // ID yang diupdate

int rows = ps.executeUpdate();
System.out.println("Data diubah: " + rows + " baris");

ps.close();
```

#### 4. DELETE

```java
String sql = "DELETE FROM produk WHERE id = ?";
PreparedStatement ps = conn.prepareStatement(sql);

ps.setInt(1, 5);  // ID yang dihapus

int rows = ps.executeUpdate();
System.out.println("Data dihapus: " + rows + " baris");

ps.close();
```

## Method Execute

### 1. executeQuery()

Untuk query **SELECT** (mengembalikan data)

```java
ResultSet rs = ps.executeQuery();
```

**Return:** ResultSet (data hasil query)

### 2. executeUpdate()

Untuk query **INSERT, UPDATE, DELETE** (mengubah data)

```java
int rows = ps.executeUpdate();
```

**Return:** int (jumlah baris yang terpengaruh)

### 3. execute()

Untuk query yang tidak diketahui jenisnya

```java
boolean hasResultSet = ps.execute();
```

**Return:**
- `true` jika menghasilkan ResultSet (SELECT)
- `false` jika tidak (INSERT/UPDATE/DELETE)

## Set Method untuk Tipe Data

| Java Type | Method | Contoh |
|-----------|--------|--------|
| String | setString(index, value) | `ps.setString(1, "Andi")` |
| int | setInt(index, value) | `ps.setInt(1, 100)` |
| long | setLong(index, value) | `ps.setLong(1, 1000L)` |
| double | setDouble(index, value) | `ps.setDouble(1, 99.99)` |
| boolean | setBoolean(index, value) | `ps.setBoolean(1, true)` |
| Date | setDate(index, value) | `ps.setDate(1, sqlDate)` |
| Time | setTime(index, value) | `ps.setTime(1, sqlTime)` |
| Timestamp | setTimestamp(index, value) | `ps.setTimestamp(1, ts)` |

## Perbandingan Statement vs PreparedStatement

| Aspek | Statement | PreparedStatement |
|-------|-----------|-------------------|
| Keamanan | ❌ Rentan SQL Injection | ✅ Aman dari SQL Injection |
| Performa | ❌ Slow (compile setiap kali) | ✅ Fast (compile sekali) |
| Parameter | ❌ Harus concat string | ✅ Pakai placeholder (?) |
| Readability | ❌ Sulit dibaca | ✅ Lebih readable |
| Best Practice | ❌ Tidak recommended | ✅ Recommended |

## Contoh SQL Injection

### Dengan Statement (BAHAYA!)

```java
// Input user
String username = txtUser.getText();  // Admin' --
String password = txtPass.getText();  // anything

// Query
String sql = "SELECT * FROM users WHERE username='" + username +
             "' AND password='" + password + "'";

// Hasil query:
// SELECT * FROM users WHERE username='Admin' --' AND password='anything'
// Komentar (--) membuat password diabaikan!
```

### Dengan PreparedStatement (AMAN!)

```java
String sql = "SELECT * FROM users WHERE username = ? AND password = ?";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setString(1, txtUser.getText());    // Admin' --
ps.setString(2, txtPass.getText());    // anything

// PreparedStatement otomatis escape karakter khusus
// String 'Admin' --' akan dicari sebagai literal string
```

## Reusable PreparedStatement

Untuk query berulang:

```java
String sql = "INSERT INTO produk (nama, harga) VALUES (?, ?)";
PreparedStatement ps = conn.prepareStatement(sql);

// Insert banyak data
String[][] data = {
    {"Laptop", "5000000"},
    {"Mouse", "50000"},
    {"Keyboard", "150000"}
};

for (String[] item : data) {
    ps.setString(1, item[0]);
    ps.setDouble(2, Double.parseDouble(item[1]));
    ps.executeUpdate();  // Cukup execute, tidak perlu prepare lagi
}

ps.close();
```

## Batch Processing

Untuk insert banyak data sekaligus (lebih efisien):

```java
String sql = "INSERT INTO produk (nama, harga) VALUES (?, ?)";
PreparedStatement ps = conn.prepareStatement(sql);

// Tambahkan ke batch
ps.setString(1, "Laptop");
ps.setDouble(2, 5000000);
ps.addBatch();

ps.setString(1, "Mouse");
ps.setDouble(2, 50000);
ps.addBatch();

ps.setString(1, "Keyboard");
ps.setDouble(2, 150000);
ps.addBatch();

// Eksekusi semua sekaligus
int[] results = ps.executeBatch();
System.out.println("Total inserted: " + results.length);

ps.close();
```

## Try-With-Resources

Cara modern (otomatis close):

```java
String sql = "SELECT * FROM produk WHERE harga > ?";

try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setDouble(1, 1000000);

    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            System.out.println(rs.getString("nama"));
        }
    }
} catch (SQLException e) {
    e.printStackTrace();
}
// PreparedStatement dan ResultSet otomatis di-close
```

## Best Practices

1. ✅ **Selalu Gunakan PreparedStatement**
   - Terutama jika ada input dari user

2. ✅ **Close Statement Setelah Dipakai**
   ```java
   finally {
       if (ps != null) ps.close();
   }
   ```

3. ✅ **Gunakan Try-With-Resources**
   ```java
   try (PreparedStatement ps = conn.prepareStatement(sql)) {
       // Auto-close
   }
   ```

4. ✅ **Validasi Input**
   ```java
   if (nama == null || nama.isEmpty()) {
       throw new IllegalArgumentException("Nama tidak boleh kosong");
   }
   ```

5. ✅ **Reuse PreparedStatement untuk Query Berulang**
   - Lebih efisien daripada buat baru terus

## Latihan

Buat program dengan requirements:

1. Buat tabel produk:
```sql
CREATE TABLE produk (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nama VARCHAR(100),
    harga DOUBLE,
    stok INT
);
```

2. Buat method di DatabaseHelper:
   - `insertProduk(String nama, double harga, int stok)` - pakai PreparedStatement
   - `getProdukByHarga(double minHarga)` - return produk dengan harga > minHarga
   - `updateStok(int id, int stokBaru)` - update stok produk
   - `deleteProduk(int id)` - hapus produk

3. Test semua method dengan data dummy

**Next:** [04 - CRUD Operations](04-CRUD-Operations.md)

---

**Referensi:**
- [PreparedStatement](https://docs.oracle.com/javase/8/docs/api/java/sql/PreparedStatement.html)
- [SQL Injection Prevention](https://www.oracle.com/java/technologies/javase/seccodeguide.html)
