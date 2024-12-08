## Bir Amblemi Dışa Aktarma

1. [Battlelog](http://battlelog.battlefield.com/bf4/) hesabınıza giriş yapın.
2. [Amblem Özelleştir](http://battlelog.battlefield.com/bf4/emblem/edit/personal) sayfasını ziyaret edin.
3. Dışa aktarmak istediğiniz amblemi seçin.
4. Konsolu açın (Ctrl-Shift-J).
5. Aşağıdaki kod parçasını konsola girerek ham amblem verilerini panoya kopyalayın:  
   `copy('emblem.emblem.load('+JSON.stringify(emblem.emblem.data,null,2)+');');`
6. Kopyaladığınız veriyi kullanışlı bir yere yapıştırın, örneğin bir gist. Ne olursa olsun.
7. Konsolu kapatın (Ctrl-Shift-J).

## Bir Amblemi İçe Aktarma

1. [Battlelog](http://battlelog.battlefield.com/bf4/) hesabınıza giriş yapın.
2. [Amblem Özelleştir](http://battlelog.battlefield.com/bf4/emblem/edit/personal) sayfasını ziyaret edin.
3. Yeni, boş bir amblem oluşturmak için "+ EKLE" düğmesine tıklayın.
4. Konsolu açın (Ctrl-Shift-J).
5. Daha önce dışa aktardığınız bir amblemin içeriğini konsola yapıştırın ve Enter tuşuna basın. `emblem.emblem.load` ile başlayan ve `;` ile biten tüm veriyi aldığınızdan emin olun. (Şimdi tüm katmanlarıyla birlikte amblemi yüklenmiş olarak görmelisiniz.)
6. Konsolu kapatın (Ctrl-Shift-J).
7. Sağ üst köşedeki "KAYDET VE KULLAN" düğmesine tıklayın.

<details>
  <summary>Kodu görmek için tıklayın</summary>
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
</details>

## GÖKTÜRK BAYRAĞI
<details>
  <summary>Kodu görmek için tıklayın</summary>

emblem.emblem.load({
  "objects": [
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 160,
      "height": 180,
      "width": 320,
      "asset": "Square",
      "selectable": false,
      "left": 160,
      "fill": "#00AEEF"
    },
    {
      "opacity": 1,
      "angle": 232.43798652796852,
      "flipX": false,
      "flipY": false,
      "top": 166.91058042978784,
      "height": 96.90125620418613,
      "width": 57.32972507723378,
      "asset": "Shield",
      "selectable": false,
      "left": 127.71467541555305,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 135.09356079129836,
      "height": 24.495970369127605,
      "width": 75.78172932694787,
      "asset": "Wingpart",
      "selectable": false,
      "left": 169.5162009782142,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 5,
      "flipX": false,
      "flipY": false,
      "top": 111.19676681817283,
      "height": 25.40315604041112,
      "width": 18.404717641391475,
      "asset": "Triangle",
      "selectable": false,
      "left": 155.9375,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 5,
      "flipX": false,
      "flipY": false,
      "top": 119.17766183193686,
      "height": 36.274777736881404,
      "width": 24.21198841541976,
      "asset": "Triangle",
      "selectable": false,
      "left": 163.52558106648553,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 248,
      "flipX": false,
      "flipY": false,
      "top": 135,
      "height": 22.834976619878322,
      "width": 10.99077046486629,
      "asset": "Triangle",
      "selectable": false,
      "left": 128.75,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 53,
      "flipX": false,
      "flipY": false,
      "top": 197.30693188586307,
      "height": 43.97209866852908,
      "width": 16.344301405737554,
      "asset": "Triangle",
      "selectable": false,
      "left": 133.75,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 252.7099940212529,
      "flipX": false,
      "flipY": false,
      "top": 158.125,
      "height": 83.90219396437084,
      "width": 23.185111065013793,
      "asset": "Emblem130",
      "selectable": false,
      "left": 198.75,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 2.103300996584778,
      "flipX": false,
      "flipY": false,
      "top": 152.53823185876527,
      "height": 45.647652962830996,
      "width": 42.22795508975731,
      "asset": "Emblem130",
      "selectable": false,
      "left": 174.8504278324711,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 298.44018685294543,
      "flipX": false,
      "flipY": false,
      "top": 202.5,
      "height": 79.79002624671917,
      "width": 35.24444848249759,
      "asset": "Emblem71",
      "selectable": false,
      "left": 98.91335379068161,
      "fill": "#00AEEF"
    },
    {
      "opacity": 1,
      "angle": 216,
      "flipX": false,
      "flipY": false,
      "top": 143.75,
      "height": 7.758893762183235,
      "width": 21.09405458089668,
      "asset": "RightTriangle",
      "selectable": false,
      "left": 203.75,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 219.5942138907851,
      "flipX": false,
      "flipY": true,
      "top": 139.375,
      "height": 23.20298641382634,
      "width": 33.74979842011104,
      "asset": "RightTriangle",
      "selectable": false,
      "left": 204.375,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 310.82954457298183,
      "flipX": false,
      "flipY": false,
      "top": 155.625,
      "height": 11.808206774625702,
      "width": 17.17557349036466,
      "asset": "RightTriangle",
      "selectable": false,
      "left": 224.375,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 322.6911976750407,
      "flipX": false,
      "flipY": true,
      "top": 171.25,
      "height": 11.084917232743209,
      "width": 18.313866289487915,
      "asset": "holiday_Tophat_detail",
      "selectable": false,
      "left": 212.5,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 356,
      "flipX": false,
      "flipY": true,
      "top": 176.25,
      "height": 9.92186402058898,
      "width": 61.62536571602087,
      "asset": "holiday_Tophat_detail",
      "selectable": false,
      "left": 183.75,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 169.0411762648566,
      "height": 7.868617015171045,
      "width": 20.991862624386382,
      "asset": "holiday_Tophat_detail",
      "selectable": false,
      "left": 198.3609364450779,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 163.54166666666666,
      "height": 17.291666666666643,
      "width": 56.248359580052515,
      "asset": "Emblem71",
      "selectable": false,
      "left": 194.5841535433071,
      "fill": "#00AEEF"
    },
    {
      "opacity": 1,
      "angle": 8,
      "flipX": false,
      "flipY": false,
      "top": 155,
      "height": 21.44413221510244,
      "width": 16.138585853433412,
      "asset": "Romb",
      "selectable": false,
      "left": 170,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 151.875,
      "height": 22.007607977534356,
      "width": 17.656325334396286,
      "asset": "Romb",
      "selectable": false,
      "left": 177.8125,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 150,
      "height": 26.396002456794502,
      "width": 21.182650749476437,
      "asset": "Romb",
      "selectable": false,
      "left": 184.3413253747382,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 1,
      "flipX": false,
      "flipY": false,
      "top": 148.75,
      "height": 29.22505160753248,
      "width": 21.994408526683852,
      "asset": "Romb",
      "selectable": false,
      "left": 191.25,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 151.875,
      "height": 23.401415049431975,
      "width": 17.611612448514386,
      "asset": "Romb",
      "selectable": false,
      "left": 197.5,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 151.25,
      "height": 23.401415049431975,
      "width": 19.430806224257182,
      "asset": "Romb",
      "selectable": false,
      "left": 204.6595968878714,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 184.4625532190978,
      "flipX": false,
      "flipY": false,
      "top": 151.5275123949552,
      "height": 23.17313307604134,
      "width": 19.701659828214737,
      "asset": "Pentagon",
      "selectable": false,
      "left": 213.3179021575751,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 352,
      "flipX": false,
      "flipY": false,
      "top": 156.25,
      "height": 17.636287871113897,
      "width": 13.27284979820193,
      "asset": "Romb",
      "selectable": false,
      "left": 221.25,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 171.8298597145377,
      "height": 13.780730764836779,
      "width": 15.948011936391834,
      "asset": "Romb",
      "selectable": false,
      "left": 182.11576446923857,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 1,
      "flipX": false,
      "flipY": false,
      "top": 170.0260177221537,
      "height": 11.952785596151543,
      "width": 8.852741018191068,
      "asset": "Pentagon",
      "selectable": false,
      "left": 174.34742757190196,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 169.375,
      "height": 14.56077518727999,
      "width": 15.31051181260341,
      "asset": "Pentagon",
      "selectable": false,
      "left": 167.5,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 171.875,
      "height": 11.897213452729405,
      "width": 12.509802861608811,
      "asset": "Pentagon",
      "selectable": false,
      "left": 188.75,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 171.875,
      "height": 11.659269183674816,
      "width": 9.87980340218833,
      "asset": "Pentagon",
      "selectable": false,
      "left": 195.0600982989058,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 358,
      "flipX": false,
      "flipY": false,
      "top": 170.625,
      "height": 10.64287769444458,
      "width": 9.004848358433861,
      "asset": "Romb",
      "selectable": false,
      "left": 201.5625,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 170.625,
      "height": 9.620318485807292,
      "width": 8.22961082714496,
      "asset": "Romb",
      "selectable": false,
      "left": 207.8125,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 345,
      "flipX": false,
      "flipY": false,
      "top": 167.37977047233224,
      "height": 3.097742245144502,
      "width": 8.70788085843634,
      "asset": "Triangle",
      "selectable": false,
      "left": 214.7499600755876,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 137.5,
      "height": 3.747102370908313,
      "width": 8.982017880446453,
      "asset": "Triangle",
      "selectable": false,
      "left": 175.625,
      "fill": "#00AEEF"
    },
    {
      "opacity": 1,
      "angle": 31.720631747828634,
      "flipX": false,
      "flipY": false,
      "top": 126.25,
      "height": 8.601019026020928,
      "width": 32.9597467083322,
      "asset": "Wingpart",
      "selectable": false,
      "left": 193.125,
      "fill": "#00AEEF"
    },
    {
      "opacity": 1,
      "angle": 314.1380487193628,
      "flipX": false,
      "flipY": true,
      "top": 181.73455885358848,
      "height": 11.812219750507184,
      "width": 36.542763009361146,
      "asset": "Wingpart",
      "selectable": false,
      "left": 146.49905095949566,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 331.5172125802346,
      "flipX": false,
      "flipY": false,
      "top": 128.75,
      "height": 19.64978140679503,
      "width": 60.78936222833397,
      "asset": "Wingpart",
      "selectable": false,
      "left": 113.75,
      "fill": "#00AEEF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 162.29726261996035,
      "height": 11.15703239247809,
      "width": 11.15703239247809,
      "asset": "Square",
      "selectable": false,
      "left": 162.5,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 172.56298819063608,
      "height": 3.875191843026898,
      "width": 3.875191843026898,
      "asset": "Square",
      "selectable": false,
      "left": 204.68681710531405,
      "fill": "#FFFFFF"
    },
    {
      "opacity": 0.99,
      "angle": 244.91557901291844,
      "flipX": false,
      "flipY": false,
      "top": 170.625,
      "height": 12.349533752544382,
      "width": 5.149858114435375,
      "asset": "Shield",
      "selectable": false,
      "left": 214.74519664305055,
      "fill": "#FFFFFF"
    }
  ]
});
</details>

## KEBAB SQUAD AMBLEMİ
emblem.emblem.load({
  "objects": [
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 117.5,
      "height": 138.4659101604433,
      "width": 279.7682011311063,
      "asset": "Dogtag",
      "selectable": false,
      "left": 155.1349035541168,
      "fill": "#898989"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 93.46334019989317,
      "height": 28.125696192874056,
      "width": 6.184515265795714,
      "asset": "Stroke",
      "selectable": false,
      "left": 65.625,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 93.54146639200425,
      "height": 26.719424734874536,
      "width": 4.9344961920184005,
      "asset": "Stroke",
      "selectable": false,
      "left": 91.875,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 104.375,
      "height": 4.322915971279144,
      "width": 10.573195816248244,
      "asset": "Line",
      "selectable": false,
      "left": 97.5,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 82.42187216877937,
      "height": 4.322915971279144,
      "width": 10.573195816248244,
      "asset": "Line",
      "selectable": false,
      "left": 96.875,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 91.875,
      "height": 4.322915971279144,
      "width": 10.573195816248244,
      "asset": "Line",
      "selectable": false,
      "left": 96.875,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 93.75,
      "height": 27.500686655985334,
      "width": 5.559505728907084,
      "asset": "Stroke",
      "selectable": false,
      "left": 113.75,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 270.9798908859366,
      "flipX": false,
      "flipY": false,
      "top": 86.1659390339582,
      "height": 14.213023709504427,
      "width": 12.330831061397856,
      "asset": "BentLine",
      "selectable": false,
      "left": 119.375,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 270.1323935749596,
      "flipX": false,
      "flipY": false,
      "top": 98.46890567885325,
      "height": 17.923888496612346,
      "width": 18.12256007279549,
      "asset": "BentLine",
      "selectable": false,
      "left": 123.125,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 93.99490724031881,
      "height": 27.725925259801077,
      "width": 28.817014212064993,
      "asset": "Emblem76",
      "selectable": false,
      "left": 147.5,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 93.75,
      "height": 5.625,
      "width": 10.573195816248244,
      "asset": "Line",
      "selectable": false,
      "left": 148.125,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 91.90405160636327,
      "height": 41.47339392952422,
      "width": 48.45902448718222,
      "asset": "Emblem129",
      "selectable": false,
      "left": 178.125,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 145.42369766102317,
      "height": 49.75963438546331,
      "width": 27.274340111524424,
      "asset": "Emblem74",
      "selectable": false,
      "left": 74.375,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 150.61211564014482,
      "height": 39.24504236122229,
      "width": 39.24504236122229,
      "asset": "BentLine",
      "selectable": false,
      "left": 157.95531338840337,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 312.81191448761865,
      "flipX": false,
      "flipY": false,
      "top": 159.375,
      "height": 18.25342384860363,
      "width": 4.313298787051849,
      "asset": "Stroke",
      "selectable": false,
      "left": 125.625,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 148.463534116745,
      "height": 40.67707300186157,
      "width": 40.67707300186157,
      "asset": "OpenCircle",
      "selectable": false,
      "left": 112.05727219581604,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 149.69823396586762,
      "height": 38.329457328065835,
      "width": 39.83782348879983,
      "asset": "Emblem76",
      "selectable": false,
      "left": 198.01040463836742,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 148.125,
      "height": 40.948684356665694,
      "width": 40.948684356665694,
      "asset": "Longrange",
      "selectable": false,
      "left": 111.875,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 148.75,
      "height": 5.625,
      "width": 16.92061416819314,
      "asset": "Line",
      "selectable": false,
      "left": 199.375,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 149.375,
      "height": 38.125,
      "width": 6.33780581455099,
      "asset": "Stroke",
      "selectable": false,
      "left": 225,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 90,
      "flipX": true,
      "flipY": true,
      "top": 149.10820605209025,
      "height": 29.362223185113095,
      "width": 38.85401461689698,
      "asset": "BentLine",
      "selectable": false,
      "left": 237.5,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 0,
      "flipX": false,
      "flipY": false,
      "top": 89.64861100657714,
      "height": 60.016257527151815,
      "width": 55.027953184170556,
      "asset": "Hooah",
      "selectable": false,
      "left": 238.14175502753216,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 45.41408317457476,
      "flipX": false,
      "flipY": false,
      "top": 84.375,
      "height": 27.03201517145632,
      "width": 6.184515265795714,
      "asset": "Stroke",
      "selectable": false,
      "left": 76.875,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 315.0408096653851,
      "flipX": false,
      "flipY": false,
      "top": 102.5,
      "height": 27.03201517145632,
      "width": 6.184515265795714,
      "asset": "Stroke",
      "selectable": false,
      "left": 78.125,
      "fill": "#000000"
    },
    {
      "opacity": 1,
      "angle": 90,
      "flipX": false,
      "flipY": false,
      "top": 112.5,
      "height": 127.6042854799198,
      "width": 10.252227101248153,
      "asset": "Stroke",
      "selectable": false,
      "left": 131.40628397531145,
      "fill": "#898989"
    },
    {
      "opacity": 1,
      "angle": 90,
      "flipX": false,
      "flipY": false,
      "top": 74.375,
      "height": 93.75,
      "width": 10.252227101248153,
      "asset": "Stroke",
      "selectable": false,
      "left": 114.47914123535156,
      "fill": "#898989"
    }
  ]
});

</details>

## Notlar

* Premium üyelerin amblemleri için 40 obje sınırı vardır.
* Premium olmayan üyelerin amblemleri için 20 obje sınırı vardır.
* Sadece Chrome tarayıcısında test edilmiştir.

## Örnekler

![BF4 amblem örnekleri](http://benalman.com/grab/b753fb.png)

Keyfini çıkarın!
