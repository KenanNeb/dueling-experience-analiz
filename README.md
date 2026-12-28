# Dueling Experience necə işləyir?

[Dueling Experience](https://duelingexperience.com) brauzerdə işləyən, pərəstişkarların hazırladığı pulsuz kart duel oyunudur. Bu sənəd oyunun texniki quruluşunu öz sözlərimlə izah edir.

**Burada oyunun kodu, şəkilləri, səsləri, modelləri və ya xəritələri yoxdur.** Bu, müstəqil texniki icmaldır: oyunun müəllifi və ya Konami ilə əlaqəsi yoxdur. Yu-Gi-Oh! Konami və Kazuki Takahashi-yə məxsus ticarət nişanıdır.

Baxılan versiyalar: sayt 4.3.67 (28 dekabr 2026) və Windows proqramının 1.0.0 paketi (4 dekabr 2026). Kod yalnız oxunub, işə salınmayıb. Server tərəfi oyunçuya göndərilmədiyi üçün onun haqqında yazılanlar müştəri kodundan çıxarılan nəticələrdir.

## Ümumi quruluş

```mermaid
flowchart LR
  A[Brauzer, Windows və ya mobil] --> B[Oyun ekranı: JavaScript]
  B --> C[Duel mühərriki: WebAssembly]
  C --> D[Kart effektləri: Lua]
  B --> E[Hesab və baza: Supabase]
  B --> F[Duel serveri]
  B --> G[3D dünya serveri: WebSocket]
```

Oyun böyük bir framework üzərində deyil, təxminən 360 JavaScript faylından ibarətdir. Hər böyük imkan (gildiya, bazar, macəra, avatar) ayrıca moduldur və ümumi qlobal obyektlər vasitəsilə danışır.

## Duel necə hesablanır

Oyun kart qaydalarını özü sıfırdan yazmayıb. Bunun üçün `ocgcore` adlı mühərrikdən, onun WebAssembly variantı olan [ocgcore-wasm](https://github.com/n1xx1/ocgcore-wasm) paketindən istifadə edir.

1. Mühərrik duelin vəziyyətini saxlayır və qaydaları tətbiq edir.
2. Hər kartın effekti ayrıca Lua skriptidir. Saytın fayl siyahısında 5873 belə skript var.
3. Mühərrik iki cür cavab verir: baş verən hadisə, yaxud oyunçuya sual (hansı kartı seçirsən, zəncir qurursanmı).
4. Ekran kodu hadisələri animasiyaya, sualları isə menyuya çevirir.

Beləliklə, qaydalar və görünüş bir-birindən ayrıdır.

## Kompüter rəqib

Rəqib iki mərhələdə qərar verir:

- **Qaydalar:** kartın Lua skriptindən onun nə etdiyini (məhv etmə, kart çəkmə, çağırma və s.) çıxarır və buna görə tez cavab seçir. Hər kart üçün ayrıca qayda yazmağa ehtiyac qalmır.
- **Simulyasiya:** real seçim varsa, mühərrikin yaddaşını ikinci nüsxəyə köçürür, cavabları növbəti gedişin sonuna qədər oynayıb müqayisə edir. Bu, ayrıca Worker-də gedir ki, ekran donmasın.

Müəllifin qeydinə görə, kompüter "ədalətli" oynayır: görə bilmədiyi kartları (əl, deck, üzü bağlı kartlar) təsadüfi təxminlərlə əvəz edir.

## Onlayn duel

Onlayn oyunda duel oyunçunun brauzerində yox, serverdə hesablanır. Brauzer yalnız həmin oyunçunun görməyə haqqı olan məlumatı alır və suallara cavab göndərir. Deck də serverdə yenidən yoxlanılır.

Rejimlər: reytinqli növbə, dostu çağırmaq, cütlük (Tag), Survival, canlı duelə baxmaq və təkrar izləmək.

## Aura

Aura deckin tərkibinə verilən xaldır. Kartlar beş kateqoriyaya bölünür, hər nüsxə kateqoriyasına görə xal əlavə edir və ya azaldır. Reytinq hesabında oyunun nəticəsi ilə yanaşı Aura da nəzərə alınır. Ən nadir kartların bir qismi hesaba daxil edilmir.

## 3D dünya (Explore)

- Xəritələr kodla yox, məlumatla təsvir olunur: döşəmənin sərhədi, bərk cisimlər, oturacaqlar, doğulma nöqtəsi və otaqlar.
- Eyni xəritə faylını brauzer də, server də işlədir. Ona görə toqquşma hər iki tərəfdə eyni hesablanır.
- Əlavə imkanlar (əşyalar, sakinlər, səma) qoşulan modullardır.
- Baxılan versiyada hamıya açıq bir xəritə var: meydan (plaza). Gildiyaların isə öz evi var.

## Digər sistemlər

| Sistem | Qısaca |
|---|---|
| Macəra | 15 saqa, rəqiblər və duellər arası gücləndirmələr |
| Avatar | 3D personaj redaktoru: saç, geyim, aksesuar, aura |
| Gildiya | Bank, ortaq kart arsenalı, səsvermə, gerb, aylıq mövsüm |
| İqtisadiyyat | Qızıl və Gem, mağaza, paketlər, oyunçular arası bazar və mübadilə |
| Relikt və ruhlar | Tək nüsxəli əşyalar və sahibi dəyişə bilən kartlar |
| Dillər | İngilis, portuqal və ispan |

## Windows proqramı

Baxılan paket Electron pəncərəsidir. Saytı açır, dəyişməyən faylları diskdən, yenilənənləri saytdan götürür. Bu sayədə oyun yeniləndikdə proqramı yenidən quraşdırmaq lazım gəlmir. Səhifəyə sistem imkanları verilmir (`sandbox` və `contextIsolation` açıqdır).

Cari 1.0.6 quraşdırıcısına baxılmayıb.

## Maraqlı mühəndislik həlləri

- **Bölünmüş məsuliyyət:** hazır qayda mühərriki və ayrıca ekran.
- **Fayl siyahısı ilə yeniləmə:** hər faylın barmaq izi yoxlanır, yalnız dəyişən fayl endirilir.
- **Ehtiyat görünüş:** kart şəkilləri tapılmasa, oyun neytral şəkillər yaradıb işləməyə davam edir.
- **Performans səviyyələri:** zəif cihazlarda yalnız vizual yük azalır, qaydalar dəyişmir.
