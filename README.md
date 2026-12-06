# MySQL ve MongoDB Mimarileri - Çoktan Seçmeli Test

**1. MySQL'de InnoDB depolama motoru kullanılırken, sistem çökmesi durumunda onaylanmış işlemlerin veri kaybına uğramadan kurtarılmasını sağlayan mekanizma aşağıdakilerden hangisidir?**
- A) Tablo düzeyinde kilitleme (Table-level locking)
- B) Redo log kaydı ile dayanıklılığın garanti edilmesi
- C) Verilerin yalnızca RAM üzerinde tutulması
- D) Otomatik yatay parçalama (Sharding)

**2. Yüksek trafikli bir e-ticaret uygulamasında MySQL üzerindeki yoğun okuma (SELECT) yükünü hafifletmek için kullanılan en uygun mimari yaklaşım nedir?**
- A) Okuma replikaları (Read Replicas) oluşturarak sorgu trafiğini dağıtmak
- B) Tüm ilişkisel tabloları tek bir metin dosyasına birleştirmek
- C) Foreign Key kısıtlamalarını tamamen kaldırmak
- D) Depolama motorunu MyISAM olarak değiştirip transaction desteğini kapatmak

**3. MongoDB'nin verileri depolarken standart metin tabanlı JSON yerine BSON (Binary JSON) formatını tercih etmesinin temel avantajı nedir?**
- A) Tüm dokümanları tek bir sabit şema altında toplanmaya zorlaması
- B) Yalnızca sayısal verileri saklayabilmesi
- C) İkili kodlama (binary encoding) sayesinde veri tarama ve ayrıştırma hızını artırması
- D) İlişkisel SQL sorgularını doğrudan çalıştırması

**4. Büyük ölçekli bir MongoDB kümesinde yatay ölçekleme (Sharding) uygulanırken, istemciden gelen bir sorgunun doğru veri parçasına (shard) yönlendirilmesini sağlayan bileşen hangisidir?**
- A) InnoDB Engine
- B) Mongos Router
- C) Buffer Pool
- D) Binlog Server

**5. MongoDB'nin dağıtık mimarisinde yer alan "Replica Sets" yapısının temel işlevi aşağıdakilerden hangisidir?**
- A) Kesintisiz erişim (High Availability) için otomatik veri kopyalama ve yedekleme sağlamak
- B) Tablolar arasındaki JOIN işlemlerini hızlandırmak
- C) Sunucu donanım kapasitesini (RAM/CPU) otomatik artırmak
- D) Verileri sıkıştırarak yalnızca soğuk depolamaya (archive) aktarmak

**6. Bir e-ticaret platformunda her ürün kategorisinin farklı teknik özelliklere (kitapta sayfa sayısı, tişörtte beden, laptopta işlemci gibi) sahip olduğu bir katalog sisteminde MongoDB'nin tercih edilme nedeni nedir?**
- A) Katı ve değişmez tablo kolonlarına sahip olması
- B) Dinamik şema yapısı sayesinde farklı alanlara sahip dokümanları bir arada tutabilmesi
- C) Yalnızca tek sunucuda çalışabilmesi
- D) Veri tekrarına kesinlikle izin vermemesi

**7. Sıfır hata toleranslı para transferleri yapan bir bankacılık çekirdek sisteminde MySQL'in MongoDB'ye kıyasla öne çıkmasını sağlayan temel özellik ikilisi hangisidir?**
- A) Şemasız yapı ve BSON desteği
- B) Tam ACID uyumluluğu ve sıkı referans bütünlüğü (Foreign Key)
- C) Bellek içi (In-memory) çalışma ve anahtar-değer (Key-Value) modeli
- D) Graf tabanlı düğüm (Node) ilişkileri

**8. MySQL ve MongoDB'nin ölçeklenebilirlik yaklaşımları karşılaştırıldığında aşağıdaki eşleştirmelerden hangisi doğrudur?**
- A) MySQL: Doğal yatay ölçekleme — MongoDB: Dikey ölçekleme ağırlıklı
- B) MySQL: Dikey ölçekleme ağırlıklı — MongoDB: Doğal yatay ölçekleme
- C) MySQL: Yalnızca bulut tabanlı ölçekleme — MongoDB: Ölçeklenemez mimari
- D) Her ikisi de yalnızca dikey olarak ölçeklenebilir

**9. Geniş veritabanı ekosistemine göre, mikrosaniye düzeyinde yanıt süresi gerektiren kullanıcı oturum yönetimi (session) ve önbellekleme (caching) işlemleri için en uygun veritabanı hangisidir?**
- A) Neo4j
- B) Cassandra
- C) Redis
- D) PostgreSQL

**10. Bir sosyal medya platformunda kullanıcıların arkadaşlık ağlarını ve dolandırıcılık (fraud) tespiti için karmaşık bağlantı zincirlerini analiz etmek isteyen bir ekip hangi veritabanı mimarisini seçmelidir?**
- A) Graf (Graph) veritabanı mimarisiyle Neo4j
- B) Sütun tabanlı (Column-family) mimariyle Cassandra
- C) Anahtar-değer (Key-Value) mimarisiyle Redis
- D) İlişkisel (RDBMS) mimariyle MySQL

---

### Cevap Anahtarı
1. **B**
2. **A**
3. **C**
4. **B**
5. **A**
6. **B**
7. **B**
8. **B**
9. **C**
10. **A**
11. **B**
12. **C**
13. **A**
