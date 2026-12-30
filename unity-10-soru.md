# Unity Oyun Motoru: 10 Değerlendirme Sorusu

**1. Karakteri takip eden kamera kodunu genellikle hangi metoda yazmak daha uygundur?**

- A) Awake
- B) Start
- C) LateUpdate
- D) OnDestroy

**2. Awake ve Start metotları arasındaki farkla ilgili hangisi doğrudur?**

- A) Start her zaman Awake'ten önce çalışır
- B) Aktif bir nesnede script devre dışı olsa da Awake çalışır, Start çalışmaz
- C) Awake her karede, Start yalnızca bir kez çalışır
- D) Awake yalnızca Editor içinde çalışır

**3. Hareket hızını Time.deltaTime ile çarpmanın amacı nedir?**

- A) Hareketi kare hızından bağımsız hale getirmek
- B) Nesnenin çarpışmalarını kapatmak
- C) Grafik kalitesini artırmak
- D) Oyunun FPS değerini sabitlemek

**4. Bir Prefab varlığında yapılan değişiklik, sahnedeki kopyaları nasıl etkiler?**

- A) Hiçbir kopya etkilenmez
- B) Sahnedeki kopyalar silinir
- C) Yalnızca ilk oluşturulan kopya güncellenir
- D) O özelliği ayrıca değiştirilmemiş (override edilmemiş) kopyalar güncellenir

**5. Physics.Raycast en çok hangi amaçla kullanılır?**

- A) Ses dosyası çalmak
- B) Bir ışın boyunca Collider olup olmadığını tespit etmek
- C) Sahne kaydetmek
- D) Animasyon klibi oluşturmak

**6. Update içinde sürekli kullanılacak bir bileşen için en doğru yaklaşım hangisidir?**

- A) Her karede GetComponent çağırmak
- B) Her karede bileşeni yeniden eklemek
- C) Bileşeni Awake içinde bir kez alıp değişkende saklamak
- D) Her karede GameObject.Find kullanmak

**7. Bir nesnenin yeni sahne yüklendiğinde yok edilmemesi için hangisi kullanılır?**

- A) DontDestroyOnLoad
- B) SetActive(false)
- C) Invoke
- D) Destroy

**8. private bir değişkene [SerializeField] eklemek ne sağlar?**

- A) Değişkeni diğer sınıflara açar
- B) Değişkeni sabit (const) yapar
- C) Değişkeni kalıcı olarak diske kaydeder
- D) Değişken private kalırken Inspector'da görünür

**9. Ses seviyesi gibi basit bir ayarı oyun kapanıp açıldığında hatırlamak için hangisi kullanılabilir?**

- A) Debug.Log
- B) PlayerPrefs
- C) Gizmos
- D) Time.timeScale

**10. Bir düşmanın engellerin etrafından dolaşarak oyuncuya ulaşması için hangi bileşen kullanılır?**

- A) AudioSource
- B) LineRenderer
- C) NavMeshAgent
- D) Light

---

## Cevap Anahtarı

1: C | 2: B | 3: A | 4: D | 5: B | 6: C | 7: A | 8: D | 9: B | 10: C
