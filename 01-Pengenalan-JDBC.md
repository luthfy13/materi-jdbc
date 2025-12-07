# 01 - Pengenalan JDBC

## Apa itu JDBC?

**JDBC (Java Database Connectivity)** adalah API standar Java untuk menghubungkan aplikasi Java dengan database relasional seperti MySQL, PostgreSQL, Oracle, SQL Server, dan lainnya.

## Mengapa Perlu JDBC?

Bayangkan Anda membuat aplikasi:
- Aplikasi kasir → perlu simpan data transaksi
- Aplikasi perpustakaan → perlu simpan data buku dan peminjam
- Aplikasi sekolah → perlu simpan data siswa dan nilai

Semua data ini perlu disimpan secara **permanen** di database. JDBC adalah jembatan antara program Java Anda dengan database.

## Konsep Dasar

```
Program Java  ←→  JDBC  ←→  Database
    (Kode)           (API)      (MySQL, dll)
```

## Komponen Utama JDBC

### 1. **Driver JDBC**
File JAR yang berisi kode untuk berkomunikasi dengan database tertentu.

Contoh:
- MySQL: `mysql-connector-j-9.2.0.jar`
- PostgreSQL: `postgresql-42.x.x.jar`
- Oracle: `ojdbc8.jar`

### 2. **Connection**
Koneksi ke database (seperti login ke database)

### 3. **Statement / PreparedStatement**
Untuk menjalankan perintah SQL (query)

### 4. **ResultSet**
Hasil dari query SELECT (data yang dikembalikan database)

## Cara Kerja JDBC

```
1. Load Driver          → Class.forName("com.mysql.cj.jdbc.Driver")
2. Buat Connection      → DriverManager.getConnection(url, user, pass)
3. Buat Statement       → conn.createStatement()
4. Eksekusi SQL         → stmt.executeQuery("SELECT ...")
5. Proses Hasil         → while(rs.next()) { ... }
6. Tutup Koneksi        → rs.close(), stmt.close(), conn.close()
```

## Contoh Sederhana

```java
import java.sql.*;

public class ContohJDBC {
    public static void main(String[] args) {
        // Informasi database
        String url = "jdbc:mysql://localhost:3306/toko";
        String user = "root";
        String password = "root";

        try {
            // 1. Load driver
            Class.forName("com.mysql.cj.jdbc.Driver");

            // 2. Buat koneksi
            Connection conn = DriverManager.getConnection(url, user, password);
            System.out.println("Koneksi berhasil!");

            // 3. Buat statement
            Statement stmt = conn.createStatement();

            // 4. Jalankan query
            ResultSet rs = stmt.executeQuery("SELECT * FROM produk");

            // 5. Tampilkan hasil
            while (rs.next()) {
                System.out.println("ID: " + rs.getInt("id"));
                System.out.println("Nama: " + rs.getString("nama"));
                System.out.println("Harga: " + rs.getDouble("harga"));
                System.out.println("---");
            }

            // 6. Tutup koneksi
            rs.close();
            stmt.close();
            conn.close();

        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

## Operasi Database dengan JDBC

### CREATE (INSERT)
Menambah data baru
```java
String sql = "INSERT INTO produk (nama, harga) VALUES ('Laptop', 5000000)";
stmt.executeUpdate(sql);
```

### READ (SELECT)
Membaca/menampilkan data
```java
String sql = "SELECT * FROM produk";
ResultSet rs = stmt.executeQuery(sql);
```

### UPDATE
Mengubah data yang sudah ada
```java
String sql = "UPDATE produk SET harga = 4500000 WHERE id = 1";
stmt.executeUpdate(sql);
```

### DELETE
Menghapus data
```java
String sql = "DELETE FROM produk WHERE id = 1";
stmt.executeUpdate(sql);
```

## Setup JDBC Driver

### 1. Download Driver
- MySQL: https://dev.mysql.com/downloads/connector/j/
- Download versi Platform Independent (ZIP)

### 2. Tambahkan ke Project

**NetBeans:**
1. Klik kanan project → Properties
2. Libraries → Classpath → Add JAR/Folder
3. Pilih file `.jar` yang sudah di-download

**Eclipse:**
1. Klik kanan project → Build Path → Configure Build Path
2. Libraries → Add External JARs
3. Pilih file `.jar`

**IntelliJ IDEA:**
1. File → Project Structure → Libraries
2. Klik + → Java → Pilih file `.jar`

## Connection String

Format umum:
```
jdbc:[database]://[host]:[port]/[nama_database]
```

Contoh untuk berbagai database:

**MySQL:**
```java
String url = "jdbc:mysql://localhost:3306/nama_database";
```

**PostgreSQL:**
```java
String url = "jdbc:postgresql://localhost:5432/nama_database";
```

**SQL Server:**
```java
String url = "jdbc:sqlserver://localhost:1433;databaseName=nama_database";
```

## Package yang Digunakan

```java
import java.sql.Connection;          // Untuk koneksi
import java.sql.DriverManager;       // Untuk manajemen driver
import java.sql.Statement;           // Untuk query biasa
import java.sql.PreparedStatement;   // Untuk query dengan parameter
import java.sql.ResultSet;           // Untuk hasil query SELECT
import java.sql.SQLException;        // Untuk handle error
```

## Error yang Sering Terjadi

### 1. ClassNotFoundException
```
java.lang.ClassNotFoundException: com.mysql.cj.jdbc.Driver
```
**Penyebab:** Driver JAR belum ditambahkan ke project
**Solusi:** Tambahkan MySQL Connector JAR ke classpath

### 2. SQLException: Access Denied
```
java.sql.SQLException: Access denied for user 'root'@'localhost'
```
**Penyebab:** Username atau password salah
**Solusi:** Periksa username dan password MySQL

### 3. SQLException: Unknown Database
```
java.sql.SQLException: Unknown database 'nama_db'
```
**Penyebab:** Database belum dibuat
**Solusi:** Buat database dulu di MySQL

### 4. Connection Refused
```
java.sql.SQLException: Connection refused
```
**Penyebab:** MySQL server tidak berjalan
**Solusi:** Start MySQL server (XAMPP, WAMP, atau MySQL service)

## Tips untuk Pemula

1. ✅ **Pastikan MySQL Server Running**
   - Buka XAMPP/WAMP dan start MySQL

2. ✅ **Buat Database Dulu**
   ```sql
   CREATE DATABASE nama_database;
   USE nama_database;
   CREATE TABLE nama_tabel (...);
   ```

3. ✅ **Test Koneksi Dulu**
   - Sebelum CRUD, test dulu apakah koneksi berhasil

4. ✅ **Selalu Close Connection**
   - Jangan lupa close setelah selesai pakai

5. ✅ **Handle Exception**
   - Pakai try-catch untuk handle error

## Latihan

Coba buat program sederhana:

1. Buat database `latihan_jdbc`
2. Buat tabel:
```sql
CREATE TABLE mahasiswa (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nama VARCHAR(100),
    nim VARCHAR(20),
    jurusan VARCHAR(50)
);
```

3. Buat program Java yang:
   - Koneksi ke database
   - Tampilkan pesan "Koneksi Berhasil!"
   - Close koneksi

**Next:** [02 - Koneksi Database](02-Koneksi-Database.md)

---

**Referensi:**
- [Oracle JDBC Tutorial](https://docs.oracle.com/javase/tutorial/jdbc/)
- [MySQL Connector/J](https://dev.mysql.com/doc/connector-j/8.0/en/)
