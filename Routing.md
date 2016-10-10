Semua strategi forwarding membutuhkan pengetahuan tentang di mana Minat dapat diteruskan (Forwarding Information Base).

**Catatan:**
Secara default, semua node memiliki FIB yang kosong. Anda membutuhkan manual mengkonfigurasi rute, menggunakan kontroler global routing, atau (tidak disarankan) mengaktifkan rute default.

Manually routes (FIB Helper)

FIB helper akan berinteraksi dengan FIB Manajer dari NFD dengan mengirimkan perintah Tujuan khusus kepada manajer untuk menambahkan / menghapus hop berikutnya dari entri FIB atau menambah rute ke FIB manual (konfigurasi manual dari FIB).

Cara Menambahkan rute ke FIB manual:



***
Ptr<Node> node = ...     // some node
std::string prefix = ... // some prefix
Ptr<ndn::Face> face = ... // NDN face that belongs to the node and through which prefix is accessible
int32_t metric = ...     // some routing metric
FibHelper::AddRoute(node, prefix, face, metric);

***

