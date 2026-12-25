# Video sahne rehberi

Bir videodaki her sahne için hangi aracın kullanılacağına karar vermeye yardım eden bir Claude becerisi. Araçları içinde taşımaz; gerektiğinde indirilirler. Genel haliyle henüz baştan sona bir videoda denenmedi.

## Gerekenler
- Beceri ekleyebilen ve kod çalıştırabilen bir Claude
- Araçları indirmek için internet erişimi
- Gerçekçi sunucu ya da yapay zekâ görseli istiyorsanız kendi üretim aracınız ve krediniz

## Kurulum
1. `SKILL.md` dosyasını indirin.
2. Claude'a beceri olarak ekleyin.
3. Yeni bir sohbet açıp bir video isteyin.

## İlk videonuz
Konu, izleyici, süre, oran, stil, sesin kimden geleceği ve gelir amacı olup olmadığını yazın:

> Video sahne rehberini kullan. Konu: evde kahve demlemek. 30 saniye, 9:16, sıcak çizgi stil, ses benden. Ticari değil. Önce tek sahne göster.

Claude sahne planını ve seçtiği araçları söyler, tek bir sahne gösterir, beğenirseniz tamamını üretir. Yayınlamadan önce videoyu kontrol edin.

## Hangi iş için ne kullanılır
| İstediğiniz | Yöntem |
| --- | --- |
| Konuşan gerçekçi sunucu | Kendi video üretim aracınız ya da çekiminiz |
| Yazı, rakam, liste kartı | Düz kod montajı |
| Beliren yazı, dolan gösterge, hareketli mekân | [cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) |
| Zaman çizelgesi, harita, arşiv anlatımı | [cinematic-skill](https://github.com/Moh4696/cinematic-skill) |
| 5 saniyelik stil sahnesi | [animation-styles](https://github.com/deenukhan/animation-styles) |

## Dikkat
- Her aracın kendi lisansı vardır; ticari işte kullanmadan önce okuyun.
- Rakamları, iddiaları ve arşiv görsellerinin künyesini kontrol edin.
- İndirilen kodu çalıştırmadan önce inceletin.
- Kredi harcanmadan ve yayınlanmadan önce onay verin.

## Sorun olursa
- Araç çalışmıyor: daha basit bir yöntemle devam edilmesini isteyin.
- Sahne fazla sade: başka stil ya da görsel üretim aracı isteyin.
- Yazılar düğmelerin altında: "Yazıları güvenli alana al" deyin.
- Türkçe harfler bozuk: yazı tipini değiştirip ğ, ş, ı, İ kontrol ettirin.
