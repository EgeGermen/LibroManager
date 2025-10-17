# LibroManager

**Yazar:** Ege Germen

## Açıklama

LibroManager, çeşitli okuma materyallerini (kitaplar, dergiler, e-kitaplar vb.) yönetmek için geliştirilmiş bir Java tabanlı bir masaüstü uygulamasıdır. Uygulama, Swing kullanılarak oluşturulmuş bir grafik arayüze ve dosya tabanlı veri kalıcılığına sahiptir. Bu proje, nesne yönelimli programlama (OOP) tasarım prensiplerini kullanarak genişletilebilir ve bakımı kolay bir yapı sunar.

## Özellikler

- Farklı türde okuma materyalleri ekleyebilme (Kitap, Roman, Dergi, Teknik Dergi, Ders Kitabı, Çizgi Roman, E-Kitap).
- Materyal türüne göre dinamik olarak değişen kullanıcı arayüzü.
- Eklenen materyalleri bir metin dosyasına (`books.txt`) kaydetme .
- Temel materyal bilgilerini (başlık, sayfa sayısı, yayıncı) ve türe özgü bilgileri (yazar, tür, vb.) yönetme.

## Sınıf Diyagramı

```
[ReadingMaterial] (Abstract)
    - title: String
    - numberOfPages: int
    - publisher: String
    + displayDetails(): void
    + describeMaterial(): void (Abstract)
    ^
    |
    +-- [Book]
    |   - author: String
    |   - primaryCharacters: String[]
    |   ^
    |   |
    |   +-- [Novel]
    |   |   - genre: String
    |   +-- [ComicBook]
    |   |   - illustrator: String
    |   +-- [EBook]
    |   |   - fileFormat: String
    |   +-- [Textbook]
    |       - subject: String
    |       - academicLevel: String
    |
    +-- [Magazine]
    |   - issueNumber: int
    |   - publicationDate: String
    |
    +-- [TechnicalJournal]
        - scope: String
        - impactFactor: double
        - volumeNumber: int
        - issueNumber: int
        - year: int

[FileHandler]
    + saveToFile(material: ReadingMaterial, filename: String): void

[ReadingMaterialUI] (JFrame)
    - ... (Swing Components)
    + main(args: String[]): void

[Test]
    + main(args: String[]): void
```

## Nasıl Derlenir ve Çalıştırılır

Projeyi derlemek ve çalıştırmak için aşağıdaki adımları izleyebilirsiniz:

1.  **Derleme:**
    Tüm `.java` dosyalarını derlemek için terminalde veya komut istemcisinde aşağıdaki komutu çalıştırın:
    ```bash
    javac *.java
    ```

2.  **Çalıştırma:**
    Uygulamayı çalıştırmak için iki seçeneğiniz vardır:

    *   **Grafik Arayüz (GUI):**
        Kullanıcı arayüzünü başlatmak için aşağıdaki komutu çalıştırın:
        ```bash
        java ReadingMaterialUI
        ```

    *   **Test Sınıfı:**
        Önceden tanımlanmış test verilerini kullanarak programın temel işlevselliğini test etmek için aşağıdaki komutu çalıştırın:
        ```bash
        java Test
        ```
        Bu komut, `books.txt` dosyasına birkaç örnek materyal ekleyecektir.
