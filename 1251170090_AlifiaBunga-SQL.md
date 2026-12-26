# SQL SELEC INTO

## Pernyataan

Pernyataan `SELEC INTO` digunakan untuk membuat tabel baru dan mengisinya dengan data dari tabel yang sudah ada.

Pernyataan `SELEC INTO` berguna untuk membuat cadangan atau membuat tabel sementara untuk keperluan analisis. 

**Catatan:** Tabel baru akan dibuat dengan nama kolom dan tipe data yang sama seperti yang ditentukan dalam tabel sumber. Namun, primary keys, index, atau batas NOT NULL tidak otomatis ikut disalin 

## Syntax SELEC INTO

Menyalin seluruh tabel ke tabel baru:


`SELEC * INTO *newtable* [ IN *external_db* ]`

`FROM *sourcetable*`

`WHERE *condition* ;`


Menyalin beberapa kolom ke tabel baru:

`SELECT *column1, column2, column3, …*`

`INTO *newtable* [ IN *external_db* ]`

`FROM *sourcetable*`

`WHERE *condition* ;`


## Contoh SQL SELECT INTO

Perintah SQL ini membuat salinan cadangan dari tabel “”:


`SELECT * INTO CostumersBackup2026`

`FROM Customers;`


Perintah SQL ini membuat salinan cadangan dari tabel “Customers” ke dalam bahasa basis data lain (‘Backup.mdb’)

`SELECT * INTO CustomersBackup2026 IN ‘Backup.mdb’

`FROM Customers`


Perintah SQL ini hanya menyalin beberapa kolom dari tabel “Customers” ke dalam tabel baru:

`SELECT CustomerName, ContactName INTO Costumers2`

`FROM Customers;`

Perintah SQL berikut hanya menyalin data pelanggan dari Amerika Serikat yang terdapat pada tabel “Customers” ke dalam tabel baru:

`SELECT * INTO US_Customers`

`FROM Customers`

`WHERE Country = ‘USA’ ;`


Perintah SQL ini menyalin data lebih dari satu ke dalam tabel baru:

`SELECT Customers.CustomerName, Orders.OrderID INTO CustomersOrder`

`FROM Customers`

`LEFT JOIN Orders ON Customers,CustomerID = Orders.CustomerID;`


**Tips:** Perintah SELECT INTO juga dapat untuk membuat tabel baru yang kosong dengan menggunakan skema dari tabel lain. Cukup tambahkan klausa WHERE yang membuat kueri tersebut tidak mengembalikan data apapun.


`SELECT * INTO *newtable*`

`FROM *sourcetable*`

`WHERE 1 = 0;`
