# Yıldız Teknik Üniversitesi Stored XSS ve IDOR açığı.

( OSINT ve hackingi birleştirince gerçekten müthiş birşey oluyor 😃 )

Öncelikle uygulamayı incelemeye başladım kayıt olup profil sayfasına girdim ve fotoğraf yükleme yerini görünce her pentesterın yapacağı gibi oraya daldım.

<img width="302" height="31" alt="resim" src="https://github.com/user-attachments/assets/2a4bab69-fb31-440e-823b-cf382620b53a" />


Uploaderın ismi aiz-uploader'dı aiz-uploader'ı biraz internette araştırmaya karar verdim belki birşey bulurum diye ve exploit DB'lerinde araştırdığım zaman BİNGO

<img width="1128" height="303" alt="resim" src="https://github.com/user-attachments/assets/31d87088-000b-443b-9b3a-7573cf7640fa" />


Uploader eklentisi 2023'de rapor edilmiş bir SVG XSS içeriyordu. Benim bulduğumu 2023'te bulup, exploitini de yayınlamışlardı
PoC: https://www.ytuyildiz.store/public/uploads/all/n8YKKgctAES2iZ1goEV7oziIAUEpENIwnt23ySrh.svg

Shell almaya çalıştım ancak asla shell alamıyoruz ben de stored xss için svg yükleyip bıraktım uploaderı.

Senaryo:
Admine burda, profil fotoğrafımda bir sorun var diyerek site linki atılır admin girer cookiesi çekilip sisteme girilir.

Sonra birkaç başka basit test yürüttüm ve https://www.ytuyildiz.store/aiz-uploader/get_file_by_ids pathini buldum.

<img width="614" height="346" alt="resim" src="https://github.com/user-attachments/assets/f2dfaa37-34e3-485c-a3a3-bb74a3bd73f0" />



Belgenin idsini yazarak; o belgeyi atan kullanıcı idsini, belgenin ne zaman yüklendiğini, belgenin en son ne zaman update edildiğini, belgenin pathni dahi görebiliyorduk.

<img width="622" height="266" alt="resim" src="https://github.com/user-attachments/assets/294fbe20-022c-4dfd-97dc-53448b72c5f7" />


Burada IDOR kokusu almıştım. Giden istekte ids kısmını değiştim ve bum.

<img width="700" height="600" alt="resim" src="https://github.com/user-attachments/assets/6cbdedb2-0c99-4c33-877a-b3cd0bfcbdd6" />



Okuduğunuz için teşekkürler.

