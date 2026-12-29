# Northwind SQL Queries — Repo 2 (26–100)

Bu depo, **Northwind** örnek veritabanı üzerinde hazırlanan 26–100 numaralı SQL sorgularını, kısa açıklamalarını ve T-SQL (SQL Server) uyumlu örnek sorgu yapılarını içerir.

> **Notlar:**
> - Listede bazı sorular tekrar etmektedir (**38–48 ≡ 51–61**, **50 ≡ 64**, **70 ≡ 79**, **71 ≡ 80**). Numaralandırma orijinal listeye göre korunmuştur.
> - Northwind örnek veritabanındaki siparişler ağırlıklı olarak **1996–1998** aralığındadır; `GETDATE()` kullanan sorgular test verisinde boş dönebilir.

## İçindekiler

- [26–37: Stok, Tarih Filtreleri, Kargo ve Geciken Siparişler](#2637-stok-tarih-filtreleri-kargo-ve-geciken-siparişler)
- [38–50: Sipariş Detayları, Çalışan Performansı ve Raporlar](#3850-sipariş-detayları-çalışan-performansı-ve-raporlar)
- [51–67: Tekrarlanan Analizler, Ülke Dağılımı ve Sipariş Vermeyenler](#5167-tekrarlanan-analizler-ülke-dağılımı-ve-sipariş-vermeyenler)
- [68–83: Müşteri/Ürün Filtreleri, Metin Aramaları ve Sıralamalar](#6883-müşteriürün-filtreleri-metin-aramaları-ve-sıralamalar)
- [84–100: İhracat, Ciro, En Uzun Müşteri ve Toplam Satışlar](#84100-i̇hracat-ciro-en-uzun-müşteri-ve-toplam-satışlar)

---

## 26–37: Stok, Tarih Filtreleri, Kargo ve Geciken Siparişler

### 26. Stokta Olmayan Ürünler ve Tedarikçileri
`UnitsInStock = 0` olan ürünlerin tedarikçi firma adı ve telefonunu `JOIN` ile getirir.

```sql
SELECT p.ProductID, p.ProductName, s.CompanyName, s.Phone
FROM Products p
INNER JOIN Suppliers s ON p.SupplierID = s.SupplierID
WHERE p.UnitsInStock = 0;
