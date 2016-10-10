Semua strategi forwarding membutuhkan pengetahuan tentang di mana Minat dapat diteruskan (Forwarding Information Base).

**Catatan:**
Secara default, semua node memiliki FIB yang kosong. Anda membutuhkan manual mengkonfigurasi rute, menggunakan kontroler global routing, atau (tidak disarankan) mengaktifkan rute default.

Manually routes (FIB Helper)

FIB helper akan berinteraksi dengan FIB Manajer dari NFD dengan mengirimkan perintah Tujuan khusus kepada manajer untuk menambahkan / menghapus hop berikutnya dari entri FIB atau menambah rute ke FIB manual (konfigurasi manual dari FIB).

Cara Menambahkan rute ke FIB manual:



***
Ptr<Node> node = ...     _// some node__

std::string prefix = ... _// some prefix__

Ptr<ndn::Face> face = ... _// NDN face that belongs to the node and through which prefix is accessible__

int32_t metric = ...     _// some routing metric__

FibHelper::AddRoute(node, prefix, face, metric);__

***

