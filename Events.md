# 1. Events

Event adalah catatan tentang **sesuatu yang sudah terjadi**, misalnya `OrderPlaced` atau `PaymentCompleted`. Karena menyatakan fakta masa lalu, event diberi nama dalam bentuk lampau dan tidak boleh diubah (*immutable*).

## Event vs Command

| Aspek | Event | Command |
| --- | --- | --- |
| Makna | Sesuatu sudah terjadi | Permintaan agar sesuatu dilakukan |
| Contoh nama | `OrderPlaced` | `PlaceOrder` |
| Penerima | Nol, satu, atau banyak; pengirim tidak peduli | Tepat satu penerima yang dituju |
| Bisa ditolak? | Tidak, fakta sudah terjadi | Ya, penerima boleh menolak |

## Isi Sebuah Event

Event biasanya berisi ID unik event, tipe event, waktu terjadi, ID entitas terkait (misalnya `orderId`), dan payload data.

```json
{
  "eventId": "e-7f3a",
  "type": "OrderPlaced",
  "occurredAt": "2026-09-28T10:15:00Z",
  "orderId": "ORD-1001",
  "customerId": "C-55",
  "total": 250000
}
```

## Tiga Pola Penggunaan Event

Menurut Martin Fowler, istilah "event-driven" sebenarnya mencakup beberapa pola berbeda:

1. **Event Notification**: event hanya memberi kabar singkat, misalnya berisi `orderId` saja. Penerima harus bertanya balik ke pengirim jika butuh detail. Ringan, tapi memunculkan ketergantungan balik.
2. **Event-Carried State Transfer**: event membawa data lengkap, sehingga penerima bisa menyimpan salinan sendiri tanpa bertanya balik. Lebih mandiri, tapi data jadi terduplikasi.
3. **Event Sourcing**: state sebuah entitas disimpan sebagai urutan event, bukan sebagai baris terbaru. Saldo rekening, misalnya, dihitung ulang dari semua transaksi.

## Kelebihan dan Tantangan

- **Kelebihan**: layanan saling lepas (*loose coupling*), mudah menambah konsumen baru, dan ada jejak historis.
- **Tantangan**: data bersifat *eventually consistent*, alur bisnis lebih sulit dilacak, dan event bisa datang dobel atau tidak berurutan.

## Bacaan Lanjutan

- [Martin Fowler: What do you mean by "Event-Driven"?](https://martinfowler.com/articles/201701-event-driven.html)
- [Microsoft Azure: Event-driven architecture style](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven)
- [Martin Fowler: Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)

---

[[← Home|Home]] | [[Message Brokers →|Message-Brokers]]
