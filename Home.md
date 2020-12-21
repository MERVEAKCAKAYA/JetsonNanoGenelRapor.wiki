<h1><b>NVIDIA JETSON NANO İLE NESNE TAKİP ALGORİTMALARININ KARŞILAŞTIRILMASI</b></h1>

<p>Bu raporda NVIDIA Jetson Nano Geliştirici Kitinde CUDA desteğiyle OpenCV kurulumu, nesne takip algoritmalarının çalıştırılması ve karşılaştırılması yapılacaktır.</p>

<img src="https://s3-us-west-2.amazonaws.com/static.pyimagesearch.com/opencv-object-tracking/opencv_object_tracking.gif">

<br></br>

<h3><b>1. KULLANILAN DONANIMLAR</b></h3>

<li>Nvidia Jetson Nano Geliştirici Kiti</li>

<br></br>

<img src="https://jonlennartaasenden.files.wordpress.com/2019/11/jetson.png?w=553" width="400" height="400">

<br></br>

<li>Nvidia Jetson Nano Geliştirici Kiti Adaptörü</li>

<br></br>

<img src="https://cdn.openzeka.com/wp-content/uploads/2019/05/adaptor-2.jpg" width="400" height="400">

<br></br>

<li>Raspberry Pi 2 Kamera</li>

<br></br>

<img src="https://www.arducam.com/wp-content/uploads/2019/06/imx219_ff_ir_nano_4.jpg" width="400" height="400">

<br></br>

<li>Monitör, Klavye, Mouse</li>

<br></br>

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQbrvrth-ep7y0YapM5FC6JiRm08e3LbwLkdA&usqp=CAU">

<br></br>


<h3><b>2. OPENCV KURULUMU</b></h3>

<p>Bu bölüm, NVIDIA Jetson Nano Geliştirici Kitinde CUDA desteğiyle OpenCV'nin nasıl kurulup kullanılacağını adım adım açıklayacaktır.</p>

<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/A.png?raw=true">

<br></br>

<p>Adımlara başlamadan önce, L4T 32.2.1 / JetPack 4.2.2'nin kurulu olduğundan ve tüm bağlantılarınızı doğru şekilde yaptığınızdan emin olun.</p>

<p><b>Adım 1 : </b>
Terminali açınız.</p>

<p><b>Adım 2 : </b>
Daha fazla alan kazanmak için LibreOffice'i aşağıdaki komut satırını kullanarak kaldırın[1].</p>

```
sudo apt-get purge libreoffice*

```
<p><b>Adım 3 : </b>
NVIDIA Jetson Nano Geliştirici Kiti 4 GB ana belleğe sahiptir. Bu, büyük derin öğrenme modellerinin çoğunu çalıştırmak veya çok büyük programları derlemek için yeterli bellek olmayabilir. Bunu düzeltelim! Bir takas dosyası  kuracağız[2]. Bunun için aşağıdaki komut satırlarını sırayla çalıştırın.</p>

```
git clone https://github.com/JetsonHacksNano/installSwapfile.git

```

```

cd installSwapfile

```

```

./installSwapfile.sh

```

<p><b>Adım 4 : </b>Artık Opencv kurulumuna başlayabilirsiniz. Bunu yapmak için önce aşağıdaki komut satırlarını sırayla çalıştırın. Bu uzun zaman alabilir. Endişelenmeyin.</p>

```
git clone https://github.com/JetsonHacksNano/buildOpenCV.git

```

```
cd buildOpenCV/

```

```
./buildOpenCV.sh |& tee openCV_build.log

```


<p><b>Adım 5 : </b>Opencv kurulumu tamamlandı. Şimdi kurulumun başarılı olup olmadığını test etmelisiniz. Bunu yapmak için, buildOpenCV dizininde olduğunuzdan emin olun. Ardından aşağıdaki komut satırlarını sırayla çalıştırın.</p>

```
python

```

```
import cv2

```

```
print cv2.__version__

```

```
print cv2.getBuildInformation()

```
<p>Bir hata mesajı almadıysanız, tebrikler! Kurulumunuz başarıyla tamamlandı.<p>

<br></br>

<h3><b>3. PROJEDE KULLANILAN PYTHON KODU</b></h3>

```
import cv2
import sys
import imutils

def gstreamer_pipeline(
    capture_width=1280,
    capture_height=720,
    display_width=1280,
    display_height=720,
    framerate=60,
    flip_method=0,
):
    return (
        "nvarguscamerasrc ! "
        "video/x-raw(memory:NVMM), "
        "width=(int)%d, height=(int)%d, "
        "format=(string)NV12, framerate=(fraction)%d/1 ! "
        "nvvidconv flip-method=%d ! "
        "video/x-raw, width=(int)%d, height=(int)%d, format=(string)BGRx ! "
        "videoconvert ! "
        "video/x-raw, format=(string)BGR ! appsink"
        % (
            capture_width,
            capture_height,
            framerate,
            flip_method,
            display_width,
            display_height,
        )
    )

(major_ver, minor_ver, subminor_ver) = (cv2.__version__).split('.')

if __name__ == '__main__' :

    # Set up tracker.
    # Instead of MIL, you can also use

    tracker_types = ['BOOSTING', 'MIL','KCF', 'TLD', 'MEDIANFLOW', 'MOSSE', 'CSRT']
    tracker_type = tracker_types[6]

    if int(major_ver) < 4 and int(minor_ver) < 3:
        tracker = cv2.Tracker_create(tracker_type)
    else:
        if tracker_type == 'BOOSTING':
            tracker = cv2.TrackerBoosting_create()
        if tracker_type == 'MIL':
            tracker = cv2.TrackerMIL_create()
        if tracker_type == 'KCF':
            tracker = cv2.TrackerKCF_create()
        if tracker_type == 'TLD':
            tracker = cv2.TrackerTLD_create()
        if tracker_type == 'MEDIANFLOW':
            tracker = cv2.TrackerMedianFlow_create()
        if tracker_type == 'MOSSE':
            tracker = cv2.TrackerMOSSE_create()
        if tracker_type == "CSRT":
            tracker = cv2.TrackerCSRT_create()
    

    # Read video
    name="car2"
    a="/home/merve/buildOpenCV/"+name+".mp4"

    video = cv2.VideoCapture(a)
    #video = cv2.VideoCapture(gstreamer_pipeline(flip_method=0), cv2.CAP_GSTREAMER)

    # Exit if video not opened.
    if not video.isOpened():
        print "Could not open video"
        sys.exit()
    
    
    # Read first frame.
    ok, frame = video.read()
    frame = imutils.resize(frame, width=500)
    if not ok:
        print 'Cannot read video file'
        sys.exit()
    frame = imutils.resize(frame, width=500)
    # Define an initial bounding box
    bbox = (287, 23, 86, 320)
    frame = imutils.resize(frame, width=500)
    # Uncomment the line below to select a different bounding box
    bbox = cv2.selectROI("Tracking",frame, False)
    frame = imutils.resize(frame, width=500)
    # Initialize tracker with first frame and bounding box
    ok = tracker.init(frame, bbox)

    while True:
        # Read a new frame
        frame = imutils.resize(frame, width=500)
        ok, frame = video.read()
        if not ok:
            break
        
        # Start timer
        timer = cv2.getTickCount()

        # Update tracker
        frame = imutils.resize(frame, width=500)
        ok, bbox = tracker.update(frame)

        # Calculate Frames per second (FPS)
        fps = cv2.getTickFrequency() / (cv2.getTickCount() - timer);

        # Draw bounding box
        if ok:
            # Tracking success
            p1 = (int(bbox[0]), int(bbox[1]))
            p2 = (int(bbox[0] + bbox[2]), int(bbox[1] + bbox[3]))
            cv2.rectangle(frame, p1, p2, (255,0,0), 2, 1)
        else :
            # Tracking failure
            frame = imutils.resize(frame, width=500)
            cv2.putText(frame, "Tracking failure detected", (100,80), cv2.FONT_HERSHEY_SIMPLEX, 0.75,(0,0,255),2)

        # Display tracker type on frame
        frame = imutils.resize(frame, width=500)
        cv2.putText(frame, tracker_type + " Tracker", (100,20), cv2.FONT_HERSHEY_SIMPLEX, 0.75, (50,170,50),2);
    
        # Display FPS on frame
        frame = imutils.resize(frame, width=500)
        cv2.putText(frame, "FPS : " + str(int(fps)), (100,50), cv2.FONT_HERSHEY_SIMPLEX, 0.75, (50,170,50), 2);

        # Display result
        frame = imutils.resize(frame, width=500)
        cv2.imshow("Tracking", frame)

        # Exit if ESC pressed
        k = cv2.waitKey(1) & 0xff
        if k == 27 : break



```


<h3><b>4. JETSON NANO'DA PYTHON KODUN ÇALIŞTIRILMASI</b></h3>
<p>Bu bölümde Jetson Nano kartı içerisine yüklenilen nesne takip kodunun nasıl çalıştıralacağı gösterilecektir. Projede kullanılan videolaradan bazılarına ve proje koduna aşağıda verilen linklerden ulaşabilirsiniz.</p>
<li><a href="https://github.com/MERVEAKCAKAYA/videos/blob/main/nascar_01.mp4">Araba Yarış Videosu1</a></li>
<li><a href="https://github.com/MERVEAKCAKAYA/videos/blob/main/nascar_02.mp4">Araba Yarış Videosu2</a></li>
<li><a href="https://github.com/MERVEAKCAKAYA/videos/blob/main/drone.mp4">Araba Videosu</a></li>
<li><a href="https://github.com/MERVEAKCAKAYA/JetsonNanoGenelRapor/blob/main/track2.py">Proje Python Kodu</a></li>

<p></p>
<p><b>Adım 1 : </b>Yukarıda verilen kodu ve videoları jetson nano kartına yükleyiniz.</p>
<p><b>Adım 2 : </b>Yüklediğiniz klasörde terminal açınız.</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/terminal.png?raw=true"></img>
<br></br>
<p><b>Adım 3 : </b>Kodu çalıştırmadan önce nesne takibini kameradan mı yoksa videolar üzerinden mi yapacağınıza karar veriniz. Kararınıza göre kod içerisinde dosya yolunu değiştiriniz.<p>


<p><b>Adım 4 : </b>Kod içerisinde bulunan nesne takip algoritmalarından ['BOOSTING', 'MIL','KCF', 'TLD', 'MEDIANFLOW', 'GOTURN', 'MOSSE', 'CSRT'] hangisini kullanacağınza seçip dizi numarasını veriniz. Kodu çalıştırmak için açtığınız terminale aşağıdaki komut satırını yazıp bekleyiniz.</p>

```
python track2.py

```

<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/kod.png?raw=true"></img>
<br></br>

<p><b>Adım 5 : </b>Açılan görüntü üzerinde takip yapılacak nesneyi mouse yardımıyla kutu içerisine alınız ve "space" tuşuna basınız. Takip başlamıştır.</p>


<h3><b>5. NESNE TAKİP ALGORİTMALARININ KARŞILAŞTIRILMASI</b></h3>

<p>Bu bölümde farklı Nesne Takip Algoritmalarını inceleyip, artıları ve eksiklerini belirteceğiz.</p>
<p><b>BOOSTING TAKİP ALGORİTMASI : </b>Bu takip algoritması, HAAR kademeli yüz dedektörünün dahili olarak kullandığı AdaBoost'un çevrimiçi bir sürümüne dayanmaktadır. Bu sınıflandırıcı, nesnenin olumlu ve olumsuz örnekleriyle çalışma zamanında eğitilmelidir. Kullanıcı (veya başka bir nesne algılama algoritması tarafından) tarafından sağlanan ilk sınırlayıcı kutu, nesne için olumlu bir örnek olarak alınır ve sınırlayıcı kutunun dışındaki birçok görüntü yaması arka plan olarak kabul edilir. Yeni bir çerçeve verildiğinde, sınıflandırıcı, önceki konumun mahallesindeki her pikselde çalıştırılır ve sınıflandırıcının puanı kaydedilir. Nesnenin yeni konumu, puanın maksimum olduğu yerdir. Şimdi sınıflandırıcı için bir pozitif örneğimiz daha var. Daha fazla çerçeve geldikçe, sınıflandırıcı bu ek verilerle güncellenir[3].</p>

<p><b>Artıları :</b> Bu algoritmanın artılarını bulmak oldukça zordur. Eski bir algoritma olduğundan pek fazla tercih edilmez. </p>

<p><b>Eksileri :</b> İzleme performansı çok kötüdür. İzlemenin ne zaman başarısız olduğunu güvenilir bir şekilde bilinemez.</p>

<p><b>Yapılan Uygulama Sonucu :</b> Yapılan uygulamada FPS oranı 10 civarında belirlenmiştir. Takip edilen nesnenin önüne başka bir nesne geldiğinde takibi kaybetmektedir. Oldukça yavaştır.</p>


<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/boosting.png?raw=true"></img>
<br></br>


<p><b>MIL TAKİP ALGORİTMASI : </b>Bu takip algoritması, fikir olarak  BOOSTING algoritmasına benzer. En büyük fark, nesnenin yalnızca mevcut konumunu olumlu bir örnek olarak değerlendirmek yerine, birkaç potansiyel olumlu örnek oluşturmak için mevcut konumun etrafındaki küçük bir alana bakmasıdır. Bu kötü bir fikirdir çünkü bu “olumlu” örneklerin çoğunda nesne merkezde değildir.MIL algoritması burada devreye girer. MIL'de, olumlu ve olumsuz örnekler değil, olumlu ve olumsuz "bags" belirtirsiniz. Pozitif bag'teki görüntülerin toplanması tüm olumlu örnekler değildir. Bunun yerine, pozitif çantadaki yalnızca bir görüntünün olumlu bir örnek olması gerekir. Örneğimizde, pozitif bir torba nesnenin mevcut konumuna ortalanmış yamayı ve ayrıca etrafındaki küçük bir alan yamaları içerir. İzlenen nesnenin mevcut konumu doğru olmasa bile, mevcut konumun çevresinden alınan numuneler pozitif çantaya konduğunda, bu çantanın nesnenin güzel bir şekilde ortalandığı en az bir görüntü içermesi iyi bir olasılıktır[3].</p>

<p><b>Artıları :</b>Performansı oldukça iyi. BOOSTING takip algoritması kadar sürüklenmez ve kısmi tıkanma altında makul bir iş çıkarır. OpenCV 3.0 kullanıyorsanız, bu sizin için mevcut en iyi izleyici olabilir. Ancak daha yüksek bir sürüm kullanıyorsanız, KCF'yi düşünün[3].</p>

<p><b>Eksileri :</b> İzleme hatası güvenilir bir şekilde rapor edilmiyor. Tam oklüzyondan kurtulmaz[3]. </p>

<p><b>Yapılan Uygulama Sonucu :</b> Yapılan uygulamada FPS oranı 5 civarında belirlenmiştir. Boosting algoritmasına kıyasla daha yavaştır. Takip edilen nesnenin önüne başka bir nesne geldiğinde takibi kaybetmediği gözlemlenmiştir.</p>

<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/mil.png?raw=true"></img>
<br></br>

<p><b>KFC TAKİP ALGORİTMASI : </b>Bu takip algoritması,Boosting ve MIL algoritmasında sunulan fikirlere dayanmaktadır.KCF, MIL algoritmasında kullanılan çoklu pozitif numunelerin büyük örtüşen bölgelere sahip olduğu gerçeğini kullanır. Bu örtüşen veriler, izlemeyi aynı anda daha hızlı ve daha doğru hale getirmek için bu izleyici tarafından kullanılan bazı güzel matematiksel özelliklere yol açar[3].</p>

<p><b>Artıları :</b>Doğruluk ve hız hem MIL'den daha iyidir hem de izleme arızasını BOOSTING ve MIL'den daha iyi rapor eder. OpenCV 3.1 ve üstünü kullanıyorsanız, çoğu uygulama için bunu kullanmanızı tavsiye edilir[3].</p>

<p><b>Eksileri :</b>Tam oklüzyondan kurtulmaz[3]. </p>

<p><b>Yapılan Uygulama Sonucu :</b> Yapılan uygulamada FPS oranı 19 civarında belirlenmiştir. Boosting ve MIL algoritmasına kıyasla daha hızlıdır. Takip edilen nesnenin önüne başka bir nesne geldiğinde takibi kaybetmediği gözlemlenmiştir.</p>

<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/kcf.png?raw=true"></img>
<br></br>

<p><b>TLD TAKİP ALGORİTMASI : </b>TLD, İzleme, öğrenme ve algılama anlamına gelir. Adından da anlaşılacağı gibi, bu izleyici uzun vadeli izleme görevini üç bileşene ayırır - (kısa vadeli) izleme, öğrenme ve algılama.Bu algoritmanın biraz etrafta atlama eğilimindedir. Örneğin, bir yayayı izliyorsanız ve olay yerinde başka yayalar varsa, bu izleyici bazen, izlemeyi planladığınızdan farklı bir yayayı geçici olarak izleyebilir. Olumlu tarafta, bu iz bir nesneyi daha büyük bir ölçekte, harekette ve kapanmada izliyor gibi görünüyor[3].</p>

<p><b>Artıları :</b>Birden çok çerçevede kapanma altında en iyi şekilde çalışır. Ayrıca, ölçek üzerindeki değişiklikleri en iyi şekilde izler[3].</p>

<p><b>Eksileri :</b>Pek çok yanlış pozitif, neredeyse kullanılamaz hale getiriyor[3]. </p>

<p><b>Yapılan Uygulama Sonucu :</b> Yapılan uygulamada FPS oranı 10 civarında belirlenmiştir. KCF algoritmasına kıyasla daha yavaştır. Takip edilen nesnenin önüne başka bir nesne geldiğinde takibi kaybettiği gözlemlenmiştir.</p>

<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/tld.png?raw=true"></img>
<br></br>

<p><b>MEDIANFLOW TAKİP ALGORİTMASI : </b>Dahili olarak, bu algoritma nesneyi zamanda hem ileri hem de geri yönde izler ve bu iki yörünge arasındaki tutarsızlıkları ölçer. Bu ForwardBackward hatasını en aza indirmeyi, izleme hatalarını güvenilir bir şekilde tespit etmelerini ve video dizilerinde güvenilir yörüngeleri seçmelerini sağlar.

Yapılan testlerde, bu izleyicinin hareket öngörülebilir ve küçük olduğunda en iyi şekilde çalıştığını görülmüştür. Takip açıkça başarısız olduğunda bile devam eden diğer takip algoritmalarından farklı olarak, bu algoritma takibin ne zaman başarısız olduğunu bilir.[3].</p>

<p><b>Artıları :</b>Mükemmel izleme hatası raporlama. Hareket öngörülebilir olduğunda ve tıkanma olmadığında çok iyi çalışır[3].</p>

<p><b>Eksileri :</b>Büyük hareket halinde başarısız olur[3]. </p>

<p><b>Yapılan Uygulama Sonucu :</b> Yapılan uygulamada FPS oranı 58 civarında belirlenmiştir. Üstte verilen  algoritmalara kıyasla daha hızlıdır. Takip için oluşturulan çerçeve boyutu video akışı sırasında büyüdüğü için nesneyi takip etmeyi kısa sürede bırakıyor.</p>

<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/medianflow.png?raw=true"></img>
<br></br>

<p><b>MOSSE TAKİP ALGORİTMASI : </b>Tek bir çerçeve kullanılarak başlatıldığında kararlı korelasyon filtreleri üreten, nesne izleme için uyarlanabilir bir korelasyon kullanır. MOSSE takip algoritması; aydınlatma, ölçek, poz ve sert olmayan deformasyonlardaki değişikliklere karşı dayanıklıdır. Ayrıca, izleyicinin nesne yeniden göründüğünde kaldığı yerden duraklamasını ve kaldığı yerden devam etmesini sağlayan tepe-yan lob oranına dayalı olarak tıkanmayı da tespit eder. MOSSE algoritması ayrıca daha yüksek bir fps'de çalışır. Olumlu yönlere eklemek için, uygulanması da çok kolaydır, diğer karmaşık izleyiciler kadar doğru ve çok daha hızlıdır. Ancak performans ölçeğinde derin öğrenmeye dayalı algortimaların gerisinde kalıyor[3].</p>

<p><b>Yapılan Uygulama Sonucu :</b> Yapılan uygulamada FPS oranı 68 civarında belirlenmiştir. Diğer tüm algoritmalara kıyasla daha hızlı bir şekilde çalışmıştır. Takip edilen nesnenin önüne başka nesneler çıksa da buna dayanıklıdır. Takibi sonuna kadar başarılı bir şekilde sürdürüyor.</p>

<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/mosse.png?raw=true"></img>
<br></br>

<p><b>CSRT TAKİP ALGORİTMASI : </b>Kanal ve Uzamsal Güvenilirlik (DCF-CSR) ile Ayrımcı Korelasyon Filtresinde, takip için çerçeveden seçilen bölgenin bir kısmına filtre desteğini ayarlamak için uzamsal güvenilirlik haritasını kullanıyoruz. Bu, seçilen bölgenin genişletilmesini ve yerelleştirilmesini ve dikdörtgen olmayan bölgelerin veya nesnelerin daha iyi izlenmesini sağlar. Yalnızca 2 standart özellik kullanır (HoG'ler ve Colornames). Aynı zamanda nispeten daha düşük bir fps'de çalışır, ancak nesne izleme için daha yüksek doğruluk sağlar[3].</p>

<p><b>Yapılan Uygulama Sonucu :</b> Yapılan uygulamada FPS oranı 11 civarında belirlenmiştir. Mosse algoritmasına kıyasla daha yavaştır. Takip edilen nesnenin önüne başka bir nesne geldiğinde takibi kaybetmediği gözlemlenmiştir. Takip başarılı fakat yavaştır.</p>

<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/csrt.png?raw=true"></img>

<h3><b>6. KAYNAKÇA</b></h3>
<p>[1] https://www.pyimagesearch.com/2020/03/25/how-to-configure-your-nvidia-jetson-nano-for-computer-vision-and-deep-learning/</p>
<p>[2] https://www.youtube.com/watch?v=tFGZjVUR_Ck</p>
<p>[3] https://www.learnopencv.com/object-tracking-using-opencv-cpp-python/</p>

