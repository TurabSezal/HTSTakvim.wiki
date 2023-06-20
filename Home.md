
HTSTakvim, C#, HTML, CSS ve JavaScript dillerini kullanarak geliştirilmiş bir MVC tabanlı takvim uygulamasıdır. Bu dokümantasyon, HTSTakvim'in kurulumu, kullanımı ve temel özellikleri hakkında bilgi sağlamaktadır.

Kurulum

Projeyi GitHub reposundan indirin veya kopyalayın.

Visual Studio'u açın ve projeyi açmak için "File" menüsünden "Open" seçeneğini seçin veya "File" menüsünden "Open Project/Solution" seçeneğini seçin.

Projeyi bulun ve seçin. Projenizin dosya uzantısı .sln (solution) olacaktır.

Projeyi açtıktan sonra, çözüm keşfi ve dosyaların yüklenmesi biraz sürebilir. Visual Studio otomatik olarak bağımlılıkları yükleyecektir.

Projeye kendi veri tabanınızı eklemeniz gerekmektedir.

Projenin Model adlı klasörün içersinden yer alan "Model1.edmx" adlı dosyanın içerisinde "Model1.Context.tt" adlı dosyanın içerisinde yer alan "Model1.Context.cs" sınıfında kullandığım veri tabanının kod seviyesini görebilirsiniz.

Projeyi derlemek ve çalıştırmak için "Debug" menüsünden "Start Debugging" seçeneğini seçebilir veya "F5" tuşuna basabilirsiniz.

Kullanım

HTSTakvim uygulaması başlatıldığında, bir takvim görüntülenecektir.

Takvimdeki etkinlikleri görüntülemek için tarihleri seçin veya takvimdeki etkinliklere tıklayın.

Etkinlik eklemek için "Yeni Olay" butonuna tıklayın ve gerekli bilgileri girin (başlık, tarih, saat vb.).

Etkinlikleri düzenlemek veya silmek için ilgili etkinliklere yan tarafında yer alan "Düzenle" ve "Sil" butonları ile ilgili etkinliği silebilir veya güncelleyebilirsiniz.

HTSTakvim'i kapatmak için program çalışırken "Çıkış" veya "Kapat" düğmesine tıklayın.

Sıkça Sorulan Sorular


S: Birden çok etkinliği aynı anda nasıl ekleyebilirim?

HTSTakvim, etkinlikleri tek tek eklemeyi destekler. Bir etkinlik ekledikten sonra, başka bir etkinlik eklemek için "Yeni Olay" Butonuna tıklayabilirsiniz.
