## MVP - qısqa tanısıw
**Model View Presenter**, qısqasha **MVP**, házirgi kúnde Android dúnyasında keń tarqalıp atırǵan baǵdarlamalastırıwdaǵı prezentaciya shablonlarınıń biri. Bul shablon baǵdarlamanıń biznes logikasın 
User Interface (UI) qatlamınan bólek basqa bir qatlamǵa alıp shıǵıwdı úgitleydi. Yaǵnıy, UI qatlamı tek paydalanıwshıǵa maǵlıwmatlardı kórsetiw menen shuǵıllanadı, al maǵliwmatlardı qayerden, qalay alıwga bólek struktura juwap beriwi kerek. 

Birinshi nawbette MVPdegi bo'limler haqqinda bir eki soz aytip otsek. 
* **M** bul jerde **Model** esaplanadi, bul mag'liwmatlar menen islewshi bolim. Magliwmat degende bul jerde mag'liwmatlar bazasinda saqlang'an, yaki sirtqi APIlardan alinatugin boliwi mumkin. Maselen, login funkciyasi ushin paydalaniwshi (User) magliwmati Model esaplanadi, ol yaki API'dan keliwi mumkin yaki lokal magliwmatlar bazasinda saqlangan boliwi mumkin.
* **V** bul **View**, yagniy Android kontekstinde *Activity*, *Fragment*, har qiyli *View* ham *Widget*ler. View'din jalgiz maqseti tek magliwmatti ekranda korsetiw. Bul degeni View ilaji barinsha "awma" boliwi kerek, yagniy ozinde hesh qanday logika bolmawi kerek. Ol tek mina knopka basildi, yaki mina teksttin renin qizilga boya degenge usagan apiwayi amellerdi bejeriwi kerek.
* **P** bul **Presenter**, usi shablonnin en tiykargi bolimi. Presenter View menen Modeldi baylanistiriwshi rolin oynaydi, ham adette bagdarlama logikasin oz ishine aladi. Maselen, ekranda qaysi knopka basilganda qaysi magliwmatti juklew bul Presenterdin' waziypasi, View tek mina knopka basildi degen xabardi Presenterge beriwi kerek, Model tek Presenter soragan magliwmatti qaytariwi kerek. Sonda View magliwmatti qayaqtan, qalay alip atirganinan xabari joq, al Modeldin qaysi ekran oni sorap atirganinan xabari bolmaydi.

Tómendegi sxemada MVPdin' bólimleri bir-biri menen qalay baylanısqanı kórsetilgen:
![mvp_diagram](https://user-images.githubusercontent.com/8268042/36638345-b7a1f5c0-1a46-11e8-88ae-cd20683e9c77.png)

Bul jerde ha'reket birinshi View'da baslanadi. Paydalaniwshi geybir ha'reket qildi deyik, maselen bir knopkani basti, bunday jagdayda View'din' jalgiz waziypasi Presenterg'a xabar beriw, minanday knopka basildi degen. Ol knopka basilgannan keyin ne ha'reket boliwi View'din' jumisi emes. Itibar bergen bolsaniz, Presenter tiykargi roldi oynaydi bul shablonda, View menen Modeldi baylanistirip. 