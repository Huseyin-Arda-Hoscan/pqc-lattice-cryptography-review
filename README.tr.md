🇬🇧 [English](README.md) | 🇹🇷 **Türkçe**

# Kuantum Sonrası Kriptografi ve Kafes Tabanlı Kriptosistemler
### Shor Tehdidinden NIST FIPS 203 (ML-KEM) ve FIPS 204 (ML-DSA) Standartlarına Matematiksel ve Mimari İnceleme

[![Lisans: CC BY 4.0](https://img.shields.io/badge/Lisans-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![NIST PQC](https://img.shields.io/badge/Standartlar-FIPS_203_%7C_FIPS_204-blue.svg)]()

Bu çalışma; klasik açık anahtarlı kriptosistemlerin (RSA, Diffie-Hellman, ECC) kuantum bilgisayarlar karşısındaki kırılganlığını analiz etmekte ve kuantum sonrası dönemin temel yapı taşı olan kafes tabanlı kriptografinin matematiksel temellerini, performans evrimini ve resmi NIST standartlarını derinlemesine incelemektedir.

📄 **[Tam Teknik Raporu İndir (PDF - 20 Sayfa)](docs/Kuantum_Sonrasi_Kriptografi_ve_Kafes_Tabanli_Kriptosistemler_Rapor.pdf)**

---

## 📌 Rapor Kapsamındaki Temel Konular

* **Kuantum Tehdidi ve Mosca Teoremi:** Shor algoritmasının ($O((\log N)^3)$) RSA ve ECC üzerindeki etkisi, *'Şimdi Depola, Sonra Çöz' (HNDL)* saldırı modeli ($X + Y > Z$) ve kuantum donanımlardaki fiziksel hassasiyet (dekoherans) darboğazı.
* **Simetrik Kriptografinin Direnci:** AES-256 ve SHA3-512 algoritmalarının Grover algoritmasının karekök hızlanmasına ($\sqrt{N}$) karşı sunduğu tam kuantum güvenliği.
* **PQC Ailelerinin Karşılaştırması:** Özet tabanlı, kod tabanlı, çok değişkenli, izojeni tabanlı ve kafes tabanlı aday ailelerin NIST standartlaştırma sürecindeki performans ve kriptanaliz sonuçları.
* **Kafes (Lattice) Teorisi ve Zor Problemler:** Unimodüler dönüşümler ($B' = B \cdot U$) ile İyi Baz (Gizli Anahtar) / Kötü Baz (Açık Anahtar) asimetrisi, SVP ve CVP/BDD problemleri, Ajtai'nin en kötü durumdan ortalama duruma indirgeme teoremi.
* **Module-LWE Mimari Evrimi:** Standart LWE ($O(n^2)$) yapısından Ring-LWE ($O(n \log n)$ NTT hızlandırması) ve dengeli güvenlik-performans sunan Module-LWE ($n=256$, $k \times k$ modül) yapısına geçiş.
* **NIST Resmi Standartları (Ağustos 2024):** Fujisaki-Okamoto dönüşümlü **FIPS 203 (ML-KEM / CRYSTALS-Kyber)** anahtar kapsülleme mekanizması ve İptalli Fiat-Shamir (Rejection Sampling) kullanan **FIPS 204 (ML-DSA / CRYSTALS-Dilithium)** dijital imza mimarisi.
* **Hibrit Geçiş ve Donanım Güvenliği:** TLS 1.3 üzerinde `X25519 + ML-KEM-768` hibrit uygulamaları, FPGA/ASIC NTT hızlandırma mimarileri ve Yan Kanal Saldırılarına (Side-Channel Attacks) karşı sabit zamanlı (constant-time) koruma yöntemleri.

---

## 📊 Beş Temel PQC Ailesinin Karşılaştırması

| PQC Ailesi | Örnek Algoritma | Kullanım Alanı | Anahtar / İmza Boyutu | Güncel Durum ve Değerlendirme |
| :--- | :--- | :--- | :--- | :--- |
| **Özet Tabanlı (Hash-Based)** | SPHINCS+ (SLH-DSA) | Sadece Dijital İmza | Çok Büyük İmza (17–40 KB) | Standartlaştı (FIPS 205); yüksek güvenlik, yavaş işlem ve büyük imza |
| **Kod Tabanlı (Code-Based)** | Classic McEliece | Şifreleme / KEM | Devasa Açık Anahtar (~1 MB) | 1978'den beri kırılmadı ancak ~1 MB PK boyutu web TLS için hantal |
| **Çok Değişkenli (Multivariate)** | Rainbow | Sadece Dijital İmza | Küçük İmza, Büyük PK | 2022'de standart bir dizüstü bilgisayarda 53 saatte **kırıldı (Elendi)** |
| **İzojeni Tabanlı (Isogeny)** | SIKE | Şifreleme / KEM | En Küçük Boyut (~330 B) | 2022'de Castryck-Decru saldırısıyla 1 saatte **kırıldı (Elendi)** |
| **Kafes Tabanlı (Lattice-Based)** | **ML-KEM & ML-DSA** | **Hem KEM Hem İmza** | **Dengeli Boyutlar (1–3 KB)** | **NIST Birincil Standartları (FIPS 203 & 204); hızlı ve verimli** |

---

## 📐 Klasik ve NIST PQC Standartları Boyut Karşılaştırması

| Algoritma | Matematiksel Dayanak | Açık Anahtar | Şifreli Metin / İmza | Kuantum Güvenliği |
| :--- | :--- | :---: | :---: | :--- |
| **ECC P-256** | Eliptik Eğri Ayrık Logaritma | 64 B | 64 B (İmza) | ❌ Kırık (Shor) |
| **RSA-2048** | Tam Sayı Çarpanlara Ayırma | 256 B | 256 B (CT/İmza) | ❌ Kırık (Shor) |
| **ML-KEM-768 (FIPS 203)** | Module-LWE | 1.184 B | 1.088 B (CT) | ✅ Güvenli (NIST Seviye 3) |
| **ML-DSA-65 (FIPS 204)** | Module-LWE & Module-SIS | 1.952 B | 3.309 B (İmza) | ✅ Güvenli (NIST Seviye 3) |
| **SPHINCS+-128f (FIPS 205)** | Tek Yönlü Özet (SHA/SHAKE) | 32 B | 17.088 B (İmza) | ✅ Güvenli (NIST Seviye 1) |

---

## 👤 Yazar ve Akademik Bağlam

* **Hazırlayan:** Hüseyin Arda Hoşcan
* **Program:** Siber Güvenlik Yüksek Lisans Programı, Lisansüstü Eğitim Enstitüsü — İstanbul Üniversitesi-Cerrahpaşa
* **Ders:** SBRG7000 – Kriptografi (Kasım 2026)

## 📄 Lisans

[![Lisans: CC BY-NC-ND 4.0](https://img.shields.io/badge/Lisans-CC_BY--NC--ND_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.tr)
Bu çalışma [Creative Commons Atıf-GayriTicari-Türetilemez 4.0 Uluslararası Lisansı (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.tr) ile lisanslanmıştır.

  
