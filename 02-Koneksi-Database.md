# 02 - Koneksi Database

## Pengenalan

Koneksi database adalah langkah pertama sebelum bisa melakukan operasi apapun. Tanpa koneksi yang berhasil, program tidak bisa mengakses data di database.

## Langkah-Langkah Koneksi

### 1. Siapkan Informasi Database

```java
String url = "jdbc:mysql://localhost:3306/nama_database";
String username = "root";
String password = "";  // atau password MySQL Anda
```

**Penjelasan:**
- `localhost` = komputer sendiri (local)
- `3306` = port default MySQL
- `nama_database` = nama database yang sudah dibuat
- `root` = username default MySQL
- `password` = password MySQL (biasanya kosong atau "root")

### 2. Load Driver JDBC

```java
Class.forName("com.mysql.cj.jdbc.Driver");
```

**Apa fungsinya?**
- Memuat class driver MySQL ke memory
- Wajib dilakukan sebelum koneksi
- Jika driver tidak ada, akan error `ClassNotFoundException`

### 3. Buat Koneksi

```java
Connection conn = DriverManager.getConnection(url, username, password);
```

**Return:**
- Object `Connection` jika berhasil
- Exception `SQLException` jika gagal

## Contoh Program Lengkap

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class TestKoneksi {
    public static void main(String[] args) {
        // Data koneksi
        String url = "jdbc:mysql://localhost:3306/toko";
        String user = "root";
        String pass = "root";

        try {
            // Load driver
            Class.forName("com.mysql.cj.jdbc.Driver");
            System.out.println("Driver berhasil dimuat");

            // Buat koneksi
            Connection conn = DriverManager.getConnection(url, user, pass);
            System.out.println("Koneksi berhasil!");

            // Cek apakah koneksi aktif
            if (conn != null && !conn.isClosed()) {
                System.out.println("Database terhubung");
            }

            // Tutup koneksi
            conn.close();
            System.out.println("Koneksi ditutup");

        } catch (ClassNotFoundException e) {
            System.out.println("Driver tidak ditemukan!");
            System.out.println("Error: " + e.getMessage());
        } catch (SQLException e) {
            System.out.println("Koneksi gagal!");
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

## Membuat Class Koneksi (Reusable)

Daripada tulis kode koneksi berulang-ulang, lebih baik buat class khusus:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DatabaseHelper {

    // Konfigurasi database
    private static final String URL = "jdbc:mysql://localhost:3306/toko";
    private static final String USER = "root";
    private static final String PASS = "root";

    /**
     * Method untuk mendapatkan koneksi database
     */
    public static Connection getConnection() {
        Connection conn = null;

        try {
            // Load driver
            Class.forName("com.mysql.cj.jdbc.Driver");

            // Buat koneksi
            conn = DriverManager.getConnection(URL, USER, PASS);
            System.out.println("Koneksi berhasil");

        } catch (ClassNotFoundException e) {
            System.out.println("Driver tidak ditemukan: " + e.getMessage());
        } catch (SQLException e) {
            System.out.println("Koneksi gagal: " + e.getMessage());
        }

        return conn;
    }

    /**
     * Method untuk menutup koneksi
     */
    public static void closeConnection(Connection conn) {
        if (conn != null) {
            try {
                conn.close();
                System.out.println("Koneksi ditutup");
            } catch (SQLException e) {
                System.out.println("Error saat menutup: " + e.getMessage());
            }
        }
    }
}
```

### Cara Menggunakan:

```java
public class ContohPakai {
    public static void main(String[] args) {
        // Buat koneksi
        Connection conn = DatabaseHelper.getConnection();

        if (conn != null) {
            // Lakukan operasi database disini...
            System.out.println("Siap digunakan!");

            // Tutup koneksi
            DatabaseHelper.closeConnection(conn);
        }
    }
}
```

## Try-With-Resources (Java 7+)

Cara modern untuk auto-close connection:

```java
try (Connection conn = DatabaseHelper.getConnection()) {

    // Kode di sini...
    System.out.println("Menggunakan koneksi");

} catch (SQLException e) {
    e.printStackTrace();
}
// Connection otomatis ditutup, tidak perlu close() manual
```

## Cek Status Koneksi

```java
Connection conn = DatabaseHelper.getConnection();

// Cek apakah koneksi berhasil
if (conn != null) {
    System.out.println("Koneksi OK");
} else {
    System.out.println("Koneksi gagal");
}

// Cek apakah koneksi masih aktif
try {
    if (!conn.isClosed()) {
        System.out.println("Koneksi masih aktif");
    }
} catch (SQLException e) {
    e.printStackTrace();
}
```

## Troubleshooting Koneksi

### Problem 1: Driver Not Found

**Error:**
```
java.lang.ClassNotFoundException: com.mysql.cj.jdbc.Driver
```

**Solusi:**
1. Download MySQL Connector JAR
2. Add JAR ke project (Build Path / Classpath)
3. Pastikan nama driver benar: `com.mysql.cj.jdbc.Driver`

### Problem 2: Access Denied

**Error:**
```
java.sql.SQLException: Access denied for user 'root'@'localhost'
```

**Solusi:**
1. Cek username dan password
2. Test login ke MySQL dengan username/password tersebut
3. Buka terminal/cmd:
   ```bash
   mysql -u root -p
   ```

### Problem 3: Unknown Database

**Error:**
```
java.sql.SQLException: Unknown database 'toko'
```

**Solusi:**
Buat database dulu di MySQL:
```sql
CREATE DATABASE toko;
```

### Problem 4: Connection Refused

**Error:**
```
java.sql.SQLException: Connection refused
```

**Solusi:**
1. Pastikan MySQL server running
2. Buka XAMPP/WAMP, start MySQL
3. Atau start MySQL service:
   ```bash
   # Windows
   net start MySQL

   # Linux/Mac
   sudo systemctl start mysql
   ```

### Problem 5: Wrong Port

**Error:**
```
Communications link failure
```

**Solusi:**
1. Cek port MySQL (default: 3306)
2. Lihat port di MySQL:
   ```sql
   SHOW VARIABLES LIKE 'port';
   ```
3. Sesuaikan di connection string

## Parameter Connection String

### Basic
```java
String url = "jdbc:mysql://localhost:3306/toko";
```

### Dengan Parameter Tambahan
```java
String url = "jdbc:mysql://localhost:3306/toko?"
           + "useSSL=false"                    // Disable SSL
           + "&serverTimezone=Asia/Jakarta"    // Set timezone
           + "&allowPublicKeyRetrieval=true";  // Allow public key
```

**Parameter Umum:**
- `useSSL=false` - Disable SSL (untuk development)
- `serverTimezone` - Set timezone server
- `useUnicode=true` - Support Unicode
- `characterEncoding=UTF-8` - Set encoding

## Koneksi ke Database Lain

### PostgreSQL
```java
Class.forName("org.postgresql.Driver");
String url = "jdbc:postgresql://localhost:5432/toko";
Connection conn = DriverManager.getConnection(url, "postgres", "pass");
```

### SQL Server
```java
Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver");
String url = "jdbc:sqlserver://localhost:1433;databaseName=toko";
Connection conn = DriverManager.getConnection(url, "sa", "pass");
```

### Oracle
```java
Class.forName("oracle.jdbc.driver.OracleDriver");
String url = "jdbc:oracle:thin:@localhost:1521:orcl";
Connection conn = DriverManager.getConnection(url, "system", "pass");
```

## Best Practices

1. ✅ **Jangan Hardcode Credentials**
   ```java
   // Buruk
   String pass = "rahasia123";

   // Baik - simpan di file konfigurasi
   Properties prop = new Properties();
   prop.load(new FileInputStream("db.properties"));
   String pass = prop.getProperty("db.password");
   ```

2. ✅ **Selalu Close Connection**
   ```java
   finally {
       if (conn != null) conn.close();
   }
   ```

3. ✅ **Gunakan Try-With-Resources**
   ```java
   try (Connection conn = getConnection()) {
       // Auto-close
   }
   ```

4. ✅ **Handle Exception Dengan Baik**
   ```java
   } catch (SQLException e) {
       System.out.println("SQL Error: " + e.getMessage());
       System.out.println("SQL State: " + e.getSQLState());
       System.out.println("Error Code: " + e.getErrorCode());
   }
   ```

5. ✅ **Test Koneksi Dulu**
   - Sebelum CRUD, test koneksi dulu berhasil atau tidak

## Latihan

Buatlah program dengan requirements:

1. Buat class `KoneksiDB` dengan method:
   - `getConnection()` - return Connection
   - `closeConnection(Connection conn)` - close koneksi

2. Buat program `Main` yang:
   - Panggil `getConnection()`
   - Tampilkan "Koneksi Berhasil" atau "Koneksi Gagal"
   - Close koneksi dengan `closeConnection()`

3. Test dengan database yang berbeda:
   - Ganti nama database, cek hasilnya
   - Ganti password salah, cek error yang muncul

**Next:** [03 - Statement dan PreparedStatement](03-Statement-PreparedStatement.md)

---

**Referensi:**
- [JDBC Connection](https://docs.oracle.com/javase/tutorial/jdbc/basics/connecting.html)
- [DriverManager](https://docs.oracle.com/javase/8/docs/api/java/sql/DriverManager.html)
