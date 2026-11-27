# MetricBiz EPO Extraction

Scripturi Python rulate în platforma EPO TIP, conectate la PATSTAT Global PROD, pentru extragerea solicitanților din România și a datelor despre cererile de brevet.

## 1. Export_solicitanti_RO.py

Extrage înregistrările cu țara `RO` care au rol de solicitant în cel puțin o cerere de brevet.

La rularea inițială documentată au fost obținute:

- 33.552 de înregistrări de solicitanți;
- 6.670 de înregistrări clasificate `COMPANY`;
- 26.882 de alte înregistrări.

Totalurile pot diferi între execuții.

Rezultatele sunt salvate în:

- `lot_00001.csv`, `lot_00002.csv` etc. — loturi de maximum 1.000 de înregistrări;
- `toti_solicitantii_RO.csv` — inventarul complet;
- `firme_clasificate_COMPANY.csv` — înregistrările clasificate drept companii;
- `ceilalti_solicitanti_de_verificat.csv` — celelalte înregistrări;
- `manifest.json` — starea exportului, totalurile și eventualele erori.

La final, numărul înregistrărilor exportate este verificat față de sursă și este generată o arhivă ZIP.

Înregistrările nu reprezintă automat firme distincte. `person_id` este un identificator PATSTAT, nu un CUI.

## 2. Export_COMPANY_bibliografie_esantion_10.py

Selectează primele 10 înregistrări COMPANY, ordonate după `person_id`, din inventarul verificat.

Pentru cererile asociate extrage:

- titlurile și rezumatele, în limbile disponibile;
- solicitanții și inventatorii;
- clasificările IPC și CPC;
- numărul, oficiul și data depunerii cererii;
- publicațiile asociate cererii.

Testul anterior pentru eșantionul documentat a identificat 14 cereri distincte, toate cu rezumat. Rezultatul unei noi execuții depinde de inventarul și datele PATSTAT utilizate.

## 3. Export_COMPANY_bibliografie_all.py

Folosește toate înregistrările din lista COMPANY și extrage aceleași informații ca scriptul pentru eșantion.

Cererile asociate mai multor companii selectate sunt exportate o singură dată, păstrând legăturile prin `person_id` în câmpul `matched_company_person_ids`.

Exportul complet a fost executat și prin jobul Java din MetricBiz CDI Data Pull. În execuția documentată au fost extrase 15.310 cereri, dintre care 5.787 fără rezumat.

## Fișiere generate de exportul bibliografic

- `solicitanti_COMPANY_selectati.csv` — înregistrările COMPANY utilizate.
- `brevete_COMPANY.csv` — câte un rând pentru fiecare cerere.
- `brevete_COMPANY.jsonl` — datele cererilor, cu listele păstrate pentru import.
- `manifest.json` — starea execuției, totalurile și eventualele erori.
- `query_timings.json` — duratele interogărilor.
- `checkpoint/` — rezultatele intermediare ale interogărilor, care pot fi reutilizate.
- `rezultat_COMPANY.zip` — arhiva fișierelor finale.

## Ordinea de rulare în EPO TIP

1. Încărcăm scripturile în folderul principal din JupyterLab.
2. Rulăm `Export_solicitanti_RO.py`.
3. Păstrăm folderul rezultat și verificăm că manifestul are starea `count_verified`.
4. Rulăm scriptul pentru eșantion sau pe cel pentru toate companiile.

Scripturile pot fi pornite dintr-o celulă de notebook:

### Exportul solicitanților

```python
%run ~/Export_solicitanti_RO.py
```

### Exportul eșantionului de 10 companii

```python
%run ~/Export_COMPANY_bibliografie_esantion_10.py
```

### Exportul tuturor înregistrărilor COMPANY

```python
%run ~/Export_COMPANY_bibliografie_all.py
```

La rularea manuală, scripturile bibliografice selectează automat cel mai recent inventar verificat, dacă nu este indicată explicit o altă cale.

Scripturile necesită acces la EPO TIP și PATSTAT. Încărcarea lor în GitHub nu le execută.

## Integrarea cu MetricBiz CDI Data Pull

Un singur job Java pornește următoarele etape:

1. Verificarea conexiunii cu TIP.
2. Exportul solicitanților din România.
3. Exportul cererilor asociate tuturor înregistrărilor COMPANY.
4. Importul rezultatelor în baza de date.

Exportul bibliografic folosește inventarul generat de aceeași execuție.

Lista companiilor este păstrată în memorie, iar cererile sunt citite pe rând din `brevete_COMPANY.jsonl`. Progresul și erorile scripturilor sunt afișate în logurile aplicației Java.

Dacă importul se întrerupe după finalizarea exportului, poate fi pornit din nou folosind fișierele deja generate în TIP.
