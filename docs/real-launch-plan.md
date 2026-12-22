    D I L PAG E · R E A L L A U N C H P L A N



    Demo se asli business tak
    Website aur app demo ready hai. Ab real launch ka matlab hai: asli domain,
    asli OTP, asli payment, aur har user ka data safe save. Ye plan step-by-step
    batata hai kya lagega, kitna kharcha aayega, aur pehle 7 din me kya karna
    hai.

       81 products ready        79 templates ke 3D worlds      Spin wheel + codes     Gaana upload


       Golu help bot




Ek line me plan
Pehle lean MVP launch karo: domain + backend + OTP login + Razorpay payment + share link. Jab
pehle orders aane lagein, tab paid plans aur app (Play Store) par paisa lagao. Fancy features (AI
song/video maker, Plus subscription) baad me.


Demo vs Real: kya badlega?

  Cheez                           Abhi demo me                          Real launch ke baad

  Address                         Demo link, sirf dekhne ke liye        Apna domain, jaise dilpage.in
                                                                        (naam final hona baki hai)

  Login / OTP                     Demo OTP 123456, screen par           Asli OTP WhatsApp / SMS / email
                                  dikhta hai                            par aayega

  Payment                         Mock slide-to-pay, paisa nahi kat-    Razorpay se UPI / card /
                                  ta                                    netbanking, paisa bank me settle

  Data                            Refresh karte hi sab gayab            Database me save: user, pages,
                                                                        orders, coins, referral

  Photos / gaane                  Browser me hi rehte hain              Cloud storage me save, share link
                                                                        par sabko dikhenge

  Share link                      Demo QR / link                        Har page ka permanent link,
                                                                        WhatsApp par bhejne layak



    Sabse important baat: demo ka design aur features reuse honge, dobara zero se nahi
    banana. Kaam sirf uske peeche asli system (backend) jodna hai.



DilPage Real Launch Plan                                                                                Page 1
T E C H S TA C K

Lean MVP stack: kam kharcha, jaldi launch
Har cheez ke liye ek hi best-fit service chuni hai, taaki accounts aur bill kam rahein. Ye sab India se
chalega aur chhote budget me start hoga.

  Hissa                       Service                       Kya karega

  Website (frontend)          Next.js                       Demo wala design hi real website banega. Fast
                                                            pages, Google search (SEO) ke liye bhi sahi.

  Database + Login +          Supabase                      Ek hi jagah: Postgres database (users, orders,
  Storage                                                   pages), login system, aur photos/gaano ki cloud
                                                            storage.

  Hosting                     Vercel                        Website 24x7 live rakhega, domain connect, auto
                                                            HTTPS (lock wala secure connection).

  Payment                     Razorpay                      UPI, cards, netbanking, wallets. India ke liye
                                                            sabse common, KYC ke baad paisa bank me
                                                            settle.

  OTP                         MSG91                         WhatsApp OTP, SMS OTP aur email OTP, teeno ek
                                                            account se.

  Domain ki hifazat           Cloudflare (DNS/CDN)          Site fast khulegi, spam/bot attack se protection.
                                                            Free plan kaafi hai shuruaat me.

  Email                       Resend ya Amazon SES          Order confirmation, receipt, password/OTP email
                                                            bhejne ke liye.


App ka kya hoga?

   Step 1: PWA (pehle)                                         Step 2: Play Store (baad me)
   Website ko hi "install" hone wala app bana                  Jab users badh jayein, tab wrapper ya React
   denge. Phone ki home screen par icon, full-                 Native se asli Android app. Ek baar ka $25
   screen chalega. Play Store ki fees aur                      developer account lagega.
   approval ka jhanjhat nahi.




    Kyun yehi stack? Supabase + Vercel dono ke free tier se shuruaat ho jayegi. Paisa tabhi lagega
    jab asli users aur orders aayenge. Agar baad me bada scale chahiye, toh yehi setup aaram se
    badhta hai, dobara banana nahi padta.


Note: Spotify connect nahi hoga, jaisa tumne bola tha. Har jagah sirf gaana upload ka option rahega.




DilPage Real Launch Plan                                                                                     Page 2
KHARCHA

Costs: December 2026 ke approx rates
Ye rates December 2026 me check kiye gaye hain. Prices badalte rehte hain, isliye kharidte time final
price confirm kar lena. Dollar wale plans par bank ka conversion + tax alag lag sakta hai.

  Cheez                           Approx cost                     Note

  .in domain (jaise dilpage.in)   Rs 549-899 / saal + 18% GST     Indian registrar par. Porkbun par
                                                                  lagbhag $7.83/saal. Pehle saal ke
                                                                  saste offer par renewal price zaroor
                                                                  dekhna.

  Vercel hosting                  Free (Hobby) phir $20 /         Hobby plan sirf personal/non-
                                  mahina (Pro)                    commercial ke liye hai. Paisa lena
                                                                  start karte hi Pro lena hoga.

  Supabase (DB + login +          Free se start, phir $25 /       Free: 500 MB database, 1 GB
  storage)                        mahina (Pro)                    storage. Ek hafte tak koi activity na
                                                                  ho toh project pause ho jata hai,
                                                                  isliye launch ke baad Pro sahi
                                                                  rahega.

  Razorpay payment                Har order par 2% + fee par      Setup/annual fees nahi. Naye
                                  18% GST (kul lagbhag 2.36%)     merchant ke liye 0% platform fee ka
                                                                  offer ho sakta hai (Rs 5 lakh tak ya
                                                                  90 din), ek baar ka lagbhag Rs 199
                                                                  KYC fee lag sakta hai. Paisa T+2
                                                                  working days me bank me settle
                                                                  hota hai.

  MSG91 SMS OTP                   Rs 0.25 / OTP (chhota pack)     5,000 OTP = Rs 1,250 + GST. Bade
                                                                  pack par rate kam hota hai.

  MSG91 WhatsApp OTP              Lagbhag Rs 0.115 / message +    Pehle 2 mahine platform fee free ho
                                  Rs 500 / mahina platform        sakti hai. WhatsApp OTP SMS se
                                                                  sasta aur fast padta hai.

  Email OTP                       Lagbhag Rs 0.03 / OTP           Sabse sasta. Isliye login me email
                                                                  OTP bhi rakhenge.

  Play Store (baad me)            Ek baar $25                     Google Play developer account. App
                                                                  launch ke time hi lagega.



    UPI par bhi fee: UPI khud free hai, lekin Razorpay apni platform fee (2% + GST) leta hai.
    Budget hamesha 2.36% maan kar banao, offer mile toh bonus samjho.




DilPage Real Launch Plan                                                                              Page 3
MONTHLY BUDGET

Har mahine kitna lagega?

   Lean start (launch ke pehle                         Growth (orders aane ke baad)
   mahine)
                                                       $45 / mahina
   Rs 1,500-2,500                                      Lagbhag Rs 4,000 ke aas-paas, dollar rate
   Ek baar ka kharcha, phir lagbhag zero               par depend.
   monthly.
                                                             Vercel Pro: $20 / mahina
       Domain: Rs 549-899 + GST (saal bhar ke                Supabase Pro: $25 / mahina
       liye)
                                                             WhatsApp OTP platform: Rs 500 /
       OTP pack: Rs 1,250 + GST (5,000 OTP)                  mahina + per message
       Vercel + Supabase: free tier                          Payment fee: har order par 2.36%
       Razorpay: sirf order aane par 2.36%




Ek order par hisaab samjho

  Template price              Razorpay fee (2.36%)                Tumhe milega (approx)

  Rs 99                       Rs 2.34                             Rs 96.66

  Rs 199                      Rs 4.70                             Rs 194.30

  Rs 499                      Rs 11.78                            Rs 487.22


Iske alawa OTP ka kharcha chhota hai: agar 1,000 log login karein aur sab WhatsApp OTP lein, toh
lagbhag Rs 115 + platform fee. Asli bada kharcha sirf tab aayega jab storage (photos/gaane) aur
traffic badhega, aur tab tak orders se paisa aa raha hoga.


    Rule simple hai: pehle free tier par launch, pehle 50-100 orders ke baad paid plan. Bina order
    ke har mahine $45 dena bekaar hai.



Chhupa hua kharcha jo yaad rakhna
    Refund: paisa wapas karne par Razorpay ki fee wapas nahi milti.

    Storage: har gaana 25 MB tak ja sakta hai. Zyada users matlab zyada storage bill, isliye upload
    limit aur compression rakhenge.
    OTP abuse: koi bot baar-baar OTP mangaye toh bill badhega. Rate limit (ek number par din me
    limited OTP) zaroor lagegi.




DilPage Real Launch Plan                                                                         Page 4
T U M H E K YA D E N A H O G A

Accounts aur documents: ye sirf tum kar sakte ho
Main code aur setup kar dunga, lekin ye accounts tumhare naam par khulenge kyunki paisa aur legal
zimmedari tumhari hogi. Password/OTP kabhi kisi ke saath share mat karna, mere saath bhi nahi.
Jahan access chahiye hoga, wahan safe invite/API key ka tareeka use karenge.


  Account                        Kya lagega

  Domain                         Tumhara UPI/card se payment. .in domain ke liye e-KYC (PAN wagera) lag
                                 sakta hai.

  Razorpay                       PAN card, bank account (jisme paisa settle hoga), business proof: GST ya
                                 Udyam registration, aur live website jisme Terms, Refund aur Privacy
                                 page hon.

  MSG91 (OTP)                    Account + OTP pack recharge. SMS ke liye DLT registration (entity,
                                 header aur template approval) lagega, isme kuch din lag sakte hain.

  WhatsApp Business              Ek alag mobile number jo WhatsApp OTP bhejne ke kaam aayega. Apna
                                 personal number mat lagana.

  Google login                   Google account se OAuth setup, taaki "Login with Google" chale.

  Bank account                   Current ya savings account jisme Razorpay settlement aayega. Naam
                                 PAN se match hona chahiye.



    Age wali baat: tum 18 ke ho, toh PAN, bank account aur ye sab accounts apne naam par khul
    sakte hain. Agar koi document abhi nahi hai (jaise PAN ya Udyam), toh wo pehle banwana
    hoga, kyunki Razorpay KYC uske bina approve nahi hoga.



Documents checklist
     PAN card

     Aadhaar (KYC ke liye)

     Bank account + cancelled cheque / statement
     Udyam registration ya GST (jo bhi ho, CA se confirm karke)
     Business ke liye alag email aur WhatsApp number




DilPage Real Launch Plan                                                                               Page 5
BUILD PHASES

Kaam kis order me hoga

     Phase 0

   Decisions final karo
   Final naam aur domain, 81 products ki final prices, refund policy, aur kaun se features pehle
   launch me honge. Ye decide hue bina aage ka kaam rukega.



     Phase 1

   Backend + login + asli OTP
   Supabase setup, user accounts, Google login, WhatsApp/SMS/email OTP, OTP rate limit. Demo
   OTP 123456 yahin khatm hoga.



     Phase 2

   Catalog, editor, pages aur share links
   81 products database se, editor ka data save, photos/gaane cloud storage me, har page ka
   permanent share link aur QR.



     Phase 3


   Payment aur paisa wala system
   Razorpay checkout (UPI/card), orders, coupons, spin wheel codes, coins aur referral. Payment
   fail/refund ka flow bhi yahin.



Phase 3 tak kya ready ho jayega
     User asli OTP se login karke apna page bana sakega
     Photo aur gaana upload hokar cloud me save hoga
     Share link kisi ko bhi bheja ja sakega, bina login khulega

     UPI/card se payment hoga aur order record banega
     Coupon, spin code, coins aur referral ka hisaab chalega


    Yahi asal launch point hai: Phase 3 complete matlab paisa lena technically possible. Uske
    baad ka kaam polish, admin aur bharosa badhane ke liye hai.




DilPage Real Launch Plan                                                                           Page 6
BUILD PHASES (CONTINUED)

Dashboard se app tak

     Phase 4

   Dashboard aur admin
   User dashboard (mere pages, orders, coins) aur tumhara admin panel: orders dekhna, refund
   karna, prices badalna, users dekhna.



     Phase 5

   Testing
   Test payments, asli OTP test, galat coupon, bada gaana upload, mobile par pura flow. Khud ek
   asli chhota order karke paisa bank me aata hai ya nahi, ye bhi check.



     Phase 6

   Launch
   Domain connect, Google search setup (SEO), analytics (kitne log aaye, kitno ne kharida),
   support email/WhatsApp, aur pehle users ko link bhejna.



     Phase 7


   App
   Pehle PWA (install hone wali website), phir jab users badhein toh Play Store app ($25 developer
   account).



Launch se pehle final checklist
     Khud ek asli order karke paisa bank me settle hua check kiya
     Galat OTP, fail payment aur refund ka flow test kiya
     Terms, Privacy, Refund aur Contact page live hain

     Support email/WhatsApp par jawab dene ka plan ready hai
     Analytics laga hai: kitne aaye, kitno ne kharida, kahan ruke
     Backup aur site-down alert set hai


    Launch ka din bada event nahi hona chahiye: pehle 10-20 logo ko link bhejo, unka feedback
    lo, galtiyan theek karo, phir sabke liye kholo.




DilPage Real Launch Plan                                                                        Page 7
SCOPE, LEGAL, RISK

Pehle kya, baad me kya

   MVP launch me (pehle)                                   Baad me (orders ke baad)
         81 products, search/filter, 3D preview               AI song maker aur video maker (asli
         OTP + Google login                                   generation)

         Editor, photo/gaana upload, share link +             Invite RSVP system
         QR                                                   Plus subscription
         Razorpay payment, coupons, spin codes                Play Store app
         Dashboard, coins, referral, help bot                 Zyada templates aur languages




Legal pages jo website par hone hi chahiye
Razorpay KYC ke liye bhi ye pages chahiye honge: Terms of Use, Privacy Policy, Refund Policy,
Digital Delivery policy (product online milta hai, courier nahi), aur Contact page (email +
WhatsApp). Main draft bana dunga, tum padhkar approve karna.

Tax/GST: kitni income par GST registration zaroori hoga, ye ek CA se confirm karna. Shuruaat me
Udyam registration kaafi ho sakta hai, lekin final salah CA ki hi manna.

Copyright: naam, templates, artwork aur text sab apna original rahega, jaise demo me hai. Kisi dusri
site ka design/text copy nahi karenge, warna legal notice aa sakta hai. User jo gaana/photo upload
kare, uski zimmedari ke liye Terms me saaf line hogi.


Risks aur unka ilaaj

  Risk                                 Ilaaj

  Razorpay KYC reject                  Documents pehle ready, website par policy pages live, business
                                       detail saaf likhi ho.

  OTP abuse se bill                    Rate limit, captcha, ek number par din ki limit, pehle
                                       email/WhatsApp OTP ko push karna.

  Storage kharcha (gaane/photos)       Upload size limit, photo compression, purane unpaid drafts auto-
                                       delete.

  Refund / chargeback                  Saaf refund policy, order ka proof (page link, delivery record) save
                                       rakhna.

  Site down hona                       Cloudflare protection, Supabase backup (Pro plan), status check
                                       aur alert.




DilPage Real Launch Plan                                                                                Page 8
PEHLE 7 DIN

First 7-day action list
  Din                Kaam                                                                  Kaun

  Day 1              Final naam decide karo, domain available hai ya nahi check            Tum + main
                     karo (2-3 backup naam bhi rakho)

  Day 2              Domain kharido, business email aur alag WhatsApp number               Tum
                     ready karo

  Day 3              Razorpay account kholo, KYC documents upload karo                     Tum

  Day 4              MSG91 account, DLT registration start (isme time lagta hai,           Tum + main
                     isliye jaldi), WhatsApp Business setup

  Day 5              Supabase + Vercel setup, backend aur login ka kaam start              Main

  Day 6              Policy pages (Terms, Privacy, Refund) draft approve karo,             Tum
                     final prices confirm karo

  Day 7              Pehla test: OTP login + test payment + share link, jo galat           Tum + main
                     mile uski list banao


Ye 7 din sirf shuruaat hai. Pura MVP (Phase 1-6) iske baad chalega. DLT aur Razorpay KYC approval me kuch din lag
sakte hain, isliye wo kaam sabse pehle start karna hai.


Tumhe ye decisions lene hain
     Final naam: DilPage hi rahega ya naya naam? Domain kaun sa (.in / .com)?

     81 products ki prices final hain, ya kuch badalna hai?
     Refund policy: kitne din me, kin conditions par refund milega?
     Business kis naam par hoga: apna naam (proprietorship) ya sirf personal?

     Support ke liye email aur WhatsApp number kaun sa hoga?
     Launch budget: lean start (Rs 1,500-2,500) theek hai?
     Pehle users kahan se laoge: Instagram, WhatsApp, doston se?


    Agla step: Day 1 wala decision lo, naam aur domain. Naam final hote hi main domain
    availability check karke dunga, phir accounts wala kaam ek-ek karke start karenge.


Prices December 2026 ke approx rates hain, kharidte time confirm kar lena. Tax/GST par final salah CA se lena.




DilPage Real Launch Plan                                                                                         Page 9
