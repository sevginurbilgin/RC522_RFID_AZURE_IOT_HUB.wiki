Welcome to the RC522_RFID_AZURE_ITO_HUB wiki!

# IoT Hub Nedir ?

IoT Hub, bulutta barındırılan ve IoT uygulamanız ve yönettiği cihazlar arasındaki iki yönlü iletişim için merkezi ileti hub’ı görevi gören, yönetilen bir hizmettir. Milyonlarca IoT cihazı ve bulutta barındırılan çözüm arka ucu arasında güvenilir ve güvenli iletişim sunan IoT çözümleri derlemek için Azure IoT Hub’ı kullanabilirsiniz. 
Hemen hemen her cihazı IoT Hub’a bağlayabilirsiniz. 
IoT Hub, hem cihazdan buluta hem de buluttan cihaza iletişimi destekler.

![](https://docs.microsoft.com/tr-tr/azure/iot-hub/media/iot-hub-message-enrichments-overview/message-enrichments-flow.png)

# IoT hub oluşturma 

* Azure Portal oturum açın. 
* Azure giriş sayfasından + kaynak oluştur düğmesini seçin ve ardından Market 'te ara alanına IoT Hub girin. 
* Arama sonuçlarından IoT Hub seçin ve ardından Oluştur' u seçin. 
* Temel bilgiler sekmesinde, alanları aşağıdaki gibi doldurun: 
* Abonelik: hub 'ınız için kullanılacak aboneliği seçin. 
* Kaynak grubu: bir kaynak grubu seçin veya yeni bir tane oluşturun. Yeni bir tane oluşturmak için Yeni oluştur ' u seçin ve kullanmak istediğiniz adı girin. Var olan bir kaynak grubunu kullanmak için bu kaynak grubunu seçin. 
* Bölge: hub 'ınızın bulunmasını istediğiniz bölgeyi seçin. Size en yakın konumu seçin. IoT Hub cihaz akışları gibi bazı özellikler yalnızca belirli bölgelerde kullanılabilir. Bu sınırlı Özellikler için desteklenen bölgelerden birini seçmeniz gerekir. 
* IoT Hub adı: hub 'ınız için bir ad girin. Bu adın küresel olarak benzersiz olması gerekir. Girdiğiniz ad kullanılabilir durumdaysa yeşil bir onay işareti görünür.

## AZURE Portal Dokümantasyonu
[https://docs.microsoft.com/tr-tr/azure/iot-hub/iot-hub-create-through-portal](https://docs.microsoft.com/tr-tr/azure/iot-hub/iot-hub-create-through-portal)



Rc522 RFID Okuyucu ve Azure Cloud ile Personel Giriş-Çıkış Takip Sistemi
[TOC]

Gereksinimler
Raspberry Pi
RFID-RC522 Modülü
Connector
Azure hesabı
1. RFID Modülü Nedir?
Izokee RFID Kit, Mfrc RC522 RFID-RC522 RF IC kart okuyucu Sensor ...

Açılımı Radio Frequency Identification yani radyo frekansı ile tanımlanır. RFID teknolojisi nesnelerin radyo dalgaları kullanılarak tanınması için kullanılan teknolojidir.

Günlük hayatta toplu taşıma biletlerinde, işyeri ve okul girişlerindeki turnikelerde karşımıza sıklıkla çıkmaktadır. Arduino ile RFID projelerini incelediğimizde kapı kilidi, bir ortamda bulunan kişi sayısı bilgisinin alınması, bilgisayar oturum kilidi, alarm sistemi gibi projelerle sıklıkla karşılaşabilirsiniz



2. Raspberryle Bağlantısı Nasıl Yapılır?
Bağlantı şeması aşağıda görüldüğü üzeredir.



Ürün Adresi

https://urun.n11.com/arduino-urunleri-ve-setleri/arduino-rc522-rfid-kit-set-raspberry-pic-P365979220?gclid=CjwKCAjwztL2BRATEiwAvnALclHxuFlOlR0qK_DcY1D4QX7UXpknKosoMBTcumFS-IF3_OL5bPtlWhoCGQYQAvD_BwE&gclsrc=aw.ds

2.1 RC522 PINOUT
RC522 pin çıkışları şematiğinden bağlantıları yaparken yararlanabilirsiniz.

Raspberry Pi 3 ile RC522 RFID Kart Okuyucu Kullanımı

3. Azure Cloud İşlemleri
İlk adım olarak https://azure.microsoft.com/tr-tr/ adresinden hesap açmak gerekiyor.
Hesap açtıktan sonra raspberryimizi tanıtmak için IoT Hub oluşturuyoruz.
6

3.1 Iot Hub Nedir?
IoT Hub, bulutta barındırılan ve IoT uygulamanız ve yönettiği cihazlar arasındaki iki yönlü iletişim için merkezi ileti hub’ı görevi gören, yönetilen bir hizmettir. Milyonlarca IoT cihazı ve bulutta barındırılan çözüm arka ucu arasında güvenilir ve güvenli iletişim sunan IoT çözümleri derlemek için Azure IoT Hub’ı kullanabilirsiniz. Hemen hemen her cihazı IoT Hub’a bağlayabilirsiniz. IoT Hub, hem cihazdan buluta hem de buluttan cihaza iletişimi destekler.

13

İÇERİK
simulateddevice.py: RFID Modülün kart idsini okumak için gerekir ve veriyi Azure clouda gönderir.

Kullanılan Kütüphaneler
from pirc522 import RFID

from azure.iot.device import IoTHubDeviceClient, Message, MethodResponse
YAPILMASI GEREKENLER
**simulateddevice.py içerisindeki CONNECTION_STRING aşağıdaki gibi düzenlenmelidir.

CONNECTION_STRING = "Connection Stringinizi yazınız."

Connection stringi raspberryi devicenızı tanımladığınız yerde bulabilirsiniz !

10

https://azure.microsoft.com/tr-tr/ sitesinde yönergeler takip edilerek:

IoT Stream
Server Database
Sql table oluşturun
ÇIKTILAR
Mobaxterm Uygulamasından raspberryde bulunan python dosyamızı çalıştırabilir ve consoleu gözlemleyebiliriz.
Resim2IOT Stream

IOT STREAM sayfasından verileri gözlemleyebiliyoruz.
Resim1

Setup aşağıdaki gibidir.
IMG_6932





