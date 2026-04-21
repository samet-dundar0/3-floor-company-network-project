Bu proje, Cisco Packet Tracer kullanılarak tasarlanmış, üç katlı bir kurumsal binanın uçtan uca ağ altyapısını simüle eder.departman bazlı segmentasyon, dinamik yönlendirme (routing) ve otomatik IP yönetimi gibi modern ağ teknolojilerini içermektedir.



Ağ MimarisiAltyapı, ölçeklenebilirlik ve güvenlik odaklı hiyerarşik bir yapıda kurulmuştur:



1\. Kat: Resepsiyon, Depo ve Lojistik Departmanları.



2\. Kat: Finans, İK ve Satış Departmanları (Merkezi Hub).



3\. Kat: BT (IT) ve Yönetim (Admin) Departmanları.







\-VLAN Segmentasyonu: Her departman, güvenliği artırmak ve yayın (broadcast) trafiğini izole etmek için kendi VLAN yapısına ayrılmıştır.



\-Inter-VLAN Routing : GigabitEthernet portları üzerinde alt-arayüzler (sub-interfaces) kullanılarak VLAN'lar arası yönlendirme sağlanmıştır.



\-Dinamik Yönlendirme (OSPF): Üç router arasında Area 0 üzerinde çalışan OSPF protokolü yapılandırılarak ağda tam erişilebilirlik sağlanmıştır.



\-DHCP Servisleri: Router'lar, tüm departmanlara otomatik IP dağıtımı yapacak şekilde DHCP sunucusu olarak yapılandırılmıştır.



\-WAN Bağlantısı: Router'lar arası iletişim, 10.10.10.x/30 subnetleri kullanılarak Serial bağlantılar üzerinden kurulmuştur.











ip adresleme planı =  https://docs.google.com/spreadsheets/d/1Eez5kYqYB8avHclOepvhsCPsLCzh8Krvmp6p0RhZ\_w4/edit?gid=1771519031#gid=1771519031

