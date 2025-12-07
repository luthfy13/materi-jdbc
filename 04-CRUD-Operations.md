# 04 - CRUD Operations

## Apa itu CRUD?

**CRUD** adalah singkatan dari 4 operasi dasar database:
- **C**reate (INSERT) - Menambah data
- **R**ead (SELECT) - Membaca data
- **U**pdate (UPDATE) - Mengubah data
- **D**elete (DELETE) - Menghapus data

Semua aplikasi database pasti menggunakan keempat operasi ini.

## Persiapan

### Buat Tabel Contoh

```sql
CREATE DATABASE db_mahasiswa;
USE db_mahasiswa;

CREATE TABLE mahasiswa (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nim VARCHAR(20) NOT NULL UNIQUE,
    nama VARCHAR(100) NOT NULL,
    jurusan VARCHAR(50),
    ipk DOUBLE
);
```

### Setup Koneksi

```java
import java.sql.*;

public class DatabaseHelper {
    private static final String URL = "jdbc:mysql://localhost:3306/db_mahasiswa";
    private static final String USER = "root";
    private static final String PASS = "root";

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }
}
```

## 1. CREATE (INSERT)

### Insert Data Baru

```java
public static void tambahMahasiswa(String nim, String nama, String jurusan, double ipk) {
    String sql = "INSERT INTO mahasiswa (nim, nama, jurusan, ipk) VALUES (?, ?, ?, ?)";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        // Set parameter
        ps.setString(1, nim);
        ps.setString(2, nama);
        ps.setString(3, jurusan);
        ps.setDouble(4, ipk);

        // Eksekusi
        int rows = ps.executeUpdate();

        if (rows > 0) {
            System.out.println("✓ Data mahasiswa berhasil ditambahkan!");
        }

    } catch (SQLException e) {
        System.out.println("✗ Error: " + e.getMessage());
    }
}
```

### Penggunaan:

```java
public static void main(String[] args) {
    tambahMahasiswa("C111100001", "Andi Wijaya", "Informatika", 3.75);
    tambahMahasiswa("C111100002", "Budi Santoso", "Sistem Informasi", 3.50);
    tambahMahasiswa("C111100003", "Citra Dewi", "Teknik Komputer", 3.90);
}
```

### Get Generated ID (Auto Increment)

```java
public static int tambahMahasiswaReturnID(String nim, String nama, String jurusan, double ipk) {
    String sql = "INSERT INTO mahasiswa (nim, nama, jurusan, ipk) VALUES (?, ?, ?, ?)";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {

        ps.setString(1, nim);
        ps.setString(2, nama);
        ps.setString(3, jurusan);
        ps.setDouble(4, ipk);

        int rows = ps.executeUpdate();

        if (rows > 0) {
            // Ambil ID yang di-generate
            ResultSet rs = ps.getGeneratedKeys();
            if (rs.next()) {
                int id = rs.getInt(1);
                System.out.println("ID baru: " + id);
                return id;
            }
        }

    } catch (SQLException e) {
        e.printStackTrace();
    }

    return -1;  // Gagal
}
```

## 2. READ (SELECT)

### Select Semua Data

```java
public static void tampilkanSemuaMahasiswa() {
    String sql = "SELECT * FROM mahasiswa ORDER BY nama";

    try (Connection conn = DatabaseHelper.getConnection();
         Statement stmt = conn.createStatement();
         ResultSet rs = stmt.executeQuery(sql)) {

        System.out.println("=== DAFTAR MAHASISWA ===");
        System.out.println("NIM\t\tNama\t\t\tJurusan\t\t\tIPK");
        System.out.println("---------------------------------------------------------------");

        while (rs.next()) {
            String nim = rs.getString("nim");
            String nama = rs.getString("nama");
            String jurusan = rs.getString("jurusan");
            double ipk = rs.getDouble("ipk");

            System.out.printf("%s\t%s\t\t%s\t\t%.2f\n", nim, nama, jurusan, ipk);
        }

    } catch (SQLException e) {
        System.out.println("Error: " + e.getMessage());
    }
}
```

### Select Berdasarkan ID

```java
public static void cariMahasiswaByNIM(String nim) {
    String sql = "SELECT * FROM mahasiswa WHERE nim = ?";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, nim);
        ResultSet rs = ps.executeQuery();

        if (rs.next()) {
            System.out.println("NIM     : " + rs.getString("nim"));
            System.out.println("Nama    : " + rs.getString("nama"));
            System.out.println("Jurusan : " + rs.getString("jurusan"));
            System.out.println("IPK     : " + rs.getDouble("ipk"));
        } else {
            System.out.println("Mahasiswa dengan NIM " + nim + " tidak ditemukan");
        }

    } catch (SQLException e) {
        System.out.println("Error: " + e.getMessage());
    }
}
```

### Select dengan WHERE (Filter)

```java
public static void cariMahasiswaByJurusan(String jurusan) {
    String sql = "SELECT * FROM mahasiswa WHERE jurusan = ? ORDER BY ipk DESC";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, jurusan);
        ResultSet rs = ps.executeQuery();

        System.out.println("Mahasiswa Jurusan: " + jurusan);
        System.out.println("-----------------------------------");

        while (rs.next()) {
            System.out.println(rs.getString("nama") + " - IPK: " + rs.getDouble("ipk"));
        }

    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

### Select dengan LIKE (Search)

```java
public static void cariMahasiswaByNama(String keyword) {
    String sql = "SELECT * FROM mahasiswa WHERE nama LIKE ?";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        // Tambahkan wildcard
        ps.setString(1, "%" + keyword + "%");
        ResultSet rs = ps.executeQuery();

        System.out.println("Hasil pencarian: " + keyword);

        while (rs.next()) {
            System.out.println("- " + rs.getString("nama") + " (" + rs.getString("nim") + ")");
        }

    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

### Select dengan Agregasi

```java
public static void hitungMahasiswa() {
    String sql = "SELECT COUNT(*) as total FROM mahasiswa";

    try (Connection conn = DatabaseHelper.getConnection();
         Statement stmt = conn.createStatement();
         ResultSet rs = stmt.executeQuery(sql)) {

        if (rs.next()) {
            int total = rs.getInt("total");
            System.out.println("Total mahasiswa: " + total);
        }

    } catch (SQLException e) {
        e.printStackTrace();
    }
}

public static void rataRataIPK() {
    String sql = "SELECT AVG(ipk) as rata FROM mahasiswa";

    try (Connection conn = DatabaseHelper.getConnection();
         Statement stmt = conn.createStatement();
         ResultSet rs = stmt.executeQuery(sql)) {

        if (rs.next()) {
            double rata = rs.getDouble("rata");
            System.out.printf("Rata-rata IPK: %.2f\n", rata);
        }

    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

## 3. UPDATE (UPDATE)

### Update Data

```java
public static void updateIPK(String nim, double ipkBaru) {
    String sql = "UPDATE mahasiswa SET ipk = ? WHERE nim = ?";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setDouble(1, ipkBaru);
        ps.setString(2, nim);

        int rows = ps.executeUpdate();

        if (rows > 0) {
            System.out.println("✓ IPK berhasil diupdate!");
        } else {
            System.out.println("✗ Mahasiswa dengan NIM " + nim + " tidak ditemukan");
        }

    } catch (SQLException e) {
        System.out.println("Error: " + e.getMessage());
    }
}
```

### Update Multiple Columns

```java
public static void updateMahasiswa(String nim, String namaBaru, String jurusanBaru, double ipkBaru) {
    String sql = "UPDATE mahasiswa SET nama = ?, jurusan = ?, ipk = ? WHERE nim = ?";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, namaBaru);
        ps.setString(2, jurusanBaru);
        ps.setDouble(3, ipkBaru);
        ps.setString(4, nim);

        int rows = ps.executeUpdate();

        if (rows > 0) {
            System.out.println("✓ Data mahasiswa berhasil diupdate!");
        } else {
            System.out.println("✗ NIM tidak ditemukan");
        }

    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

### Update dengan Kondisi

```java
public static void naikkanIPK(double bonus) {
    // Naikkan IPK semua mahasiswa sebesar bonus
    String sql = "UPDATE mahasiswa SET ipk = ipk + ? WHERE ipk + ? <= 4.0";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setDouble(1, bonus);
        ps.setDouble(2, bonus);

        int rows = ps.executeUpdate();
        System.out.println("IPK dinaikkan untuk " + rows + " mahasiswa");

    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

## 4. DELETE (DELETE)

### Delete Berdasarkan ID

```java
public static void hapusMahasiswa(String nim) {
    String sql = "DELETE FROM mahasiswa WHERE nim = ?";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, nim);

        int rows = ps.executeUpdate();

        if (rows > 0) {
            System.out.println("✓ Data mahasiswa berhasil dihapus!");
        } else {
            System.out.println("✗ Mahasiswa dengan NIM " + nim + " tidak ditemukan");
        }

    } catch (SQLException e) {
        System.out.println("Error: " + e.getMessage());
    }
}
```

### Delete dengan Konfirmasi

```java
public static void hapusMahasiswaKonfirmasi(String nim) {
    // Tampilkan data dulu
    String sqlSelect = "SELECT * FROM mahasiswa WHERE nim = ?";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sqlSelect)) {

        ps.setString(1, nim);
        ResultSet rs = ps.executeQuery();

        if (rs.next()) {
            String nama = rs.getString("nama");

            // Konfirmasi
            System.out.println("Hapus mahasiswa: " + nama + " (" + nim + ")?");
            System.out.print("Ketik 'YA' untuk konfirmasi: ");

            Scanner scanner = new Scanner(System.in);
            String konfirmasi = scanner.nextLine();

            if (konfirmasi.equalsIgnoreCase("YA")) {
                // Hapus
                String sqlDelete = "DELETE FROM mahasiswa WHERE nim = ?";
                PreparedStatement psDelete = conn.prepareStatement(sqlDelete);
                psDelete.setString(1, nim);
                psDelete.executeUpdate();

                System.out.println("✓ Data berhasil dihapus!");
            } else {
                System.out.println("Hapus dibatalkan");
            }

        } else {
            System.out.println("NIM tidak ditemukan");
        }

    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

### Delete dengan Kondisi

```java
public static void hapusMahasiswaIPKRendah(double batasIPK) {
    String sql = "DELETE FROM mahasiswa WHERE ipk < ?";

    try (Connection conn = DatabaseHelper.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setDouble(1, batasIPK);

        int rows = ps.executeUpdate();
        System.out.println(rows + " mahasiswa dengan IPK < " + batasIPK + " dihapus");

    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

## Transaction (Bonus)

Untuk operasi yang harus semua berhasil atau semua gagal:

```java
public static void transferIPK(String nimDari, String nimKe, double nilai) {
    Connection conn = null;

    try {
        conn = DatabaseHelper.getConnection();

        // Matikan auto-commit
        conn.setAutoCommit(false);

        // Query 1: Kurangi IPK
        String sql1 = "UPDATE mahasiswa SET ipk = ipk - ? WHERE nim = ?";
        PreparedStatement ps1 = conn.prepareStatement(sql1);
        ps1.setDouble(1, nilai);
        ps1.setString(2, nimDari);
        ps1.executeUpdate();

        // Query 2: Tambah IPK
        String sql2 = "UPDATE mahasiswa SET ipk = ipk + ? WHERE nim = ?";
        PreparedStatement ps2 = conn.prepareStatement(sql2);
        ps2.setDouble(1, nilai);
        ps2.setString(2, nimKe);
        ps2.executeUpdate();

        // Commit jika semua berhasil
        conn.commit();
        System.out.println("✓ Transfer IPK berhasil!");

    } catch (SQLException e) {
        // Rollback jika ada error
        try {
            if (conn != null) {
                conn.rollback();
                System.out.println("✗ Transfer dibatalkan!");
            }
        } catch (SQLException ex) {
            ex.printStackTrace();
        }
        e.printStackTrace();

    } finally {
        try {
            if (conn != null) {
                conn.setAutoCommit(true);  // Kembalikan auto-commit
                conn.close();
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

## Latihan

Buat program lengkap dengan menu:

```
=== APLIKASI DATA MAHASISWA ===
1. Tambah Mahasiswa
2. Lihat Semua Mahasiswa
3. Cari Mahasiswa (by NIM)
4. Update IPK
5. Hapus Mahasiswa
6. Keluar

Pilih menu: _
```

Implementasikan semua fungsi CRUD di atas!

**Next:** [05 - ResultSet dan Pengolahan Data](05-ResultSet-Data.md)

---

**Referensi:**
- [JDBC CRUD Tutorial](https://docs.oracle.com/javase/tutorial/jdbc/basics/index.html)
- [PreparedStatement](https://docs.oracle.com/javase/8/docs/api/java/sql/PreparedStatement.html)
