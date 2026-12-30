# Q

Ab data center, server or cloud computing ky baray main kuch seekhty hain


Pehly too mujy btao ky normal data center main jo computers hoty hain woh sub web servers hoty hain ya phir kuch data centers main jo computers hoty hain woh storage too provide krty hain lekin website ko host krny ki ijazat mhi dety jaisy google drive sy space milna waghaira. Isi tarah Cloud data centers main bhi jo computers hoty hain woh bhi sub web servers hoty hain ya phir kuch web servers or kuch sirf storage dety hain.

Kiunky main data center main rakhy computer ko samj nhi paa rha na ky kya woh server hota hai ya phir normal computer. Aik baat too mujy pata hai ky normal computer main web server ka software install kiya jata hai taab jaa kr woh server banta hai warna woh normal computer rehta hai. 

Ab aik baat ky kya web server ka software install krny ky baad iusi web server ky software main jaisy apache ya nigix main hi backend bhi installed milta hai jaisy php waghaira ya phir yeh alag softwares hain or hamy alag sy install krna parhta hai. Phir isi tarah database bhi hai yani DBMS, DBMS ka too suna hai ky woh khud aik server hota hai yani iusay alag sy install kiya jata hai.

Ab chalo maan lety hain ky aik normal computer main yeh 3 softwares install kiye jaty hain 1 web server 2 DBMS server 3 backend. Lekin phir jo data centers main hazaron computers pary hoty hain iun sub main haar computer main kitny software hoo skty hain yani aik normal computer main kitny web servers or kitny DBMS or kitny backends install hoo skty hain. Yani agar 10 computers hain too phir kitny softwares hongy haar computer main.


Aik or baat bhi mujy yaad ayi ky XAMMP ky zariye inn 3eeno ko aik hi baar install kiya jaa skta hai lekin yeh teeno alag cheezein yani softwares hain.

# A

Tumne bilkul root level se socha hai aur bohat hi zabardast points pakray hain (khaas kar XAMPP wali baat!). Tumhari sari confusion ko bilkul aasaan aur step-by-step Roman Urdu mein clear karte hain.
### 1. Data Center mein rakha Computer kya hota hai? (Normal vs Cloud Data Center)
Sab se pehle yeh samjho ke **Server koi jadui machine nahi hoti**. Data center mein jo "computers" rakhe hote hain (jinhein *Rack Servers* ya *Blade Servers* kehte hain), woh hardware ke lehaz se bilkul wahi hain jo tumhara ghar wala PC hai—bas unka **CPU bohat zyada powerful** hota hai (e.g., 64 ya 128 cores), **RAM bohat zyada** hoti hai (e.g., 256 GB ya 1 TB), aur unmein **Hard Drives/SSDs ka dher** laga hota hai (aur monitor ya keyboard nahi laga hota).
Ab sawal yeh hai ke kya data center ke **saare** computers Web Server hote hain?
**Jawab: Nahi!**
Chahe **Normal Data Center** ho ya **Cloud Data Center** (jaise AWS, Google Cloud):
Wahan hazaron computers ko unke **kaam (Role)** ke hisab se baanta jata hai:
 * **Compute / Web Servers:** Kuch computers par Web Server aur Backend software chalaya jata hai taake woh websites aur apps ko run kar sakein.
 * **Storage Servers:** Kuch computers mein sirf aur sirf bhari-bharkam Hard Drives/SSDs lagayi jati hain. Un par website run karne ki ijazat ya software nahi hota, balkay unka kaam sirf files save karna hota hai (jaise Google Drive, Dropbox, ya AWS S3).
 * **Database Servers:** Kuch computers ko sirf heavy Databases (MySQL, MongoDB) chalane ke liye rakha jata hai.
 * **Networking / Security Machines:** Kuch machines sirf traffic control karne (Load Balancers) aur security (Firewalls) ke liye hoti hain.
*(Note: Normal aur Cloud data center ke hardware mein buniyadi farq yeh hai ke Cloud data center mein "Virtualization" software chalta hai jo ek baray computer ke andar 50 chote-chote virtual computers (VMs) bana deta hai).*
### 2. Web Server, Backend, aur DBMS — Kya yeh ek hain ya alag?
Tumhara andaza **100% sahi** hai! Yeh teeno **bilkul alag-alag softwares** hain.
Jab tum ek khali computer (Linux ya Windows server) par **Apache** ya **Nginx** install karte ho, toh uske andar **PHP, Python, ya Node.js (Backend) pehle se installed NAHI milta**.
 * **Web Server (Apache / Nginx):** Iska kaam sirf ek "Receptionist" jaisa hai. Jab user browser se request bhejta hai, toh Nginx/Apache usay receive karta hai. Agar user ne koi simple image ya HTML file mangi hai, toh Web Server khud hi de deta hai.
 * **Backend (PHP, Python, Node.js):** Agar user ne login kiya hai ya koi form submit kiya hai (logic wala kaam), toh Apache/Nginx us request ko aagay **PHP** ya **Python** ke paas bhej deta hai—jo ke ek alag software hai aur tumhein server par **alag se install** karna parta hai (aur phir Apache/Nginx ki config file mein batana parta hai ke PHP kahan para hai).
 * **DBMS (MySQL, MariaDB, PostgreSQL):** Bilkul sahi suna tumne! DBMS khud ek alag software aur ek background service (server) hota hai. Isay bhi **alag se install** karna parta hai.
**Tumhari XAMPP wali baat:**
Tumne bilkul sahi pakra! **XAMPP** koi ek software nahi hai, balkay ek **Bundle (Package)** hai. Developers ki aasani ke liye kisi ne **A**pache + **M**ariaDB (Database) + **P**HP ko ek hi installer mein pack kar diya taake tumhein baar-baar alag install aur configure na karna paray. Asal production servers (Linux) par hum in teeno ko alag-alag commands se install karte hain.
### 3. Agar Data Center mein 10 Computers hain, toh har Computer par kitne Softwares honge?
Yahan aata hai asal architectural magic! Tumne socha ke shayad har computer par yeh teeno softwares (Web + Backend + DB) dale jate hain. **Asal mein aisa nahi hota!**
Ek hi computer par teeno cheezein (Web Server + Backend + Database) sirf **choti websites** ya **practice (jaise tumhara XAMPP)** mein rakhi jati hain.
Bari companies aur Data Centers mein **Separation of Concerns** (kaam ki taqseem) ka usool chalta hai. Agar hamare paas **10 computers** hain, toh unhein aise taqseem kiya jayega:
 * **Computers 1 se 5 (Web + Backend Servers):** In 5 computers par **sirf Web Server (Nginx) aur Backend (PHP/Node.js)** install hoga. In par Database (DBMS) install **NAHI** hoga. Kyun? Taake agar website par achanak 1 lakh log aa jayein, toh yeh 5 computers mil kar traffic sambhal lein.
 * **Computers 6 se 8 (Database Servers):** In 3 computers par **sirf DBMS (MySQL)** install hoga. In par koi Nginx ya PHP nahi hoga. Inka saara CPU aur RAM sirf aur sirf data search aur save karne par lagega. (Web servers network ke zariye in DB servers se connect honge).
 * **Computers 9 aur 10 (Storage / Backup / Load Balancer):** Ek computer par **Load Balancer** software hoga (jo aane wale users ko bari-bari pehle 5 web servers par bhejega), aur dusre par **Storage** ka software hoga jahan users ki profile pictures aur videos save hongi.
**Aur ek computer par ek hi type ke kitne softwares ho sakte hain?**
Aam taur par ek server machine par **1 hi Web Server** (ya toh Apache ya Nginx) aur **1 hi main DBMS** chalta hai taake woh poori machine ki RAM aur CPU ko apni marzi se istemal kar sake aur aapas mein ports (jaise Port 80 ya 3306) ka takrao (conflict) na ho.
### Ek Line mein Khulasa:
Data center ke computers aam PCs ke "baray bhai" hain. Unmein se har computer ko ek **khaas duty** di jati hai—kisi ko sirf Web Server banaya jata hai, kisi ko sirf Database Server, aur kisi ko sirf Storage Server—aur in teeno ke softwares bilkul alag-alag install kiye jate hain.

# Q

Ab agar cloud computing ky data centers ko seekhna shuru karein too iss main aik computer normal web server data center waly computer sy bhot zyada heavy hota hai iss main aik computer main Virtualization software chalta hai yani aik computer main 50 different OS chal skty hain yani 50 Windows ya linux waghaira, agar web server bnana hon aisy computer ko too phir iss main kaisy settings karein gy kitny web server ky softwares, dbms ky softwares or backend ky softwares install hongy. Or agar yeh computer sirf storage provide krta hai too phir yeh normal data center waly computer sy kitni zyada storage dy ga.

# A

### 1. Cloud Data Center ka heavy server: Settings aur Software ki ginti
Pehle ek choti si correction: ek heavy physical server mein **50 alag-alag full OS** (jaise 50 Windows/Linux) aam taur par ek saath *tabhi* chalte hain jab hardware bohot zyada bara ho; practical cloud mein **Hypervisor** (jaise KVM, VMware ESXi, Hyper-V) physical CPU, RAM, aur disk ko baant kar **VMs (Instances)** banata hai.
Ab jab is heavy physical machine ko **Web Server** banana ho, toh settings aise hoti hain:
 1. **Host Layer (Hypervisor):** Sab se neeche virtualization software chalta hai—is par Apache, Nginx, PHP, ya MySQL **install nahi** kiye jate.
 2. **Guest Layer (VMs / Containers):** Upar 10, 20, ya 50 Virtual Machines banti hain. Har VM apna alag OS chalati hai.
 3. **App Stack inside VMs:**
   * **Web Server:** Har web VM mein aam taur par **1** hi main web server (Nginx ya Apache) hota hai.
   * **Backend:** Har web VM mein **1** main runtime/stack (jaise PHP-FPM, Node.js, ya Python) hota hai.
   * **DBMS:** Agar architecture separated hai, toh **DB VMs** mein **1** DBMS (MySQL/PostgreSQL) hota hai—web VMs mein nahi.
   * *Total count ka rule:* 50 VMs hain toh "50 Apache + 50 PHP" *tabhi* honge jab 50on VMs web apps chala rahi hon; agar 30 VMs sirf APIs/workers hain ya empty customer VMs hain, toh wahan woh stack nahi hoga.
### 2. Agar yeh heavy computer sirf Storage de, toh normal se kitni zyada?
Yahan bhi **exact multiple** fix nahi hota, kyunki storage **disk bays, RAID/SAN, aur tiers** par depend karti hai—lekin farq aise samjho:
 * **Normal / Entry Server:** Kuch TBs se le kar dozens of TBs tak (limited bays aur local disks).
 * **Cloud Storage / SAN Node:** **Bohat zyada** (aksar hundreds of TBs se petabyte-scale pools tak, shared racks, replication, aur deduplication ke saath)—lekin **sirf ek box ki aukaat se nahi**, balkay **cluster/networked storage** ki wajah se.
 * Aur yaad rakho: **Storage server** par web server/DBMS chalane ki zaroorat nahi hoti; uska kaam blocks/objects/files serve karna hota hai.
