# Studentski planer

Mobilna aplikacija za organizaciju studentskih obaveza i automatsko planiranje učenja.

> Diplomski rad. Projekat je u fazi planiranja, a funkcionalnosti navedene ispod predstavljaju planirani obim.

## O aplikaciji

Studenti pored predavanja i ispita često imaju posao, treninge i druge privatne obaveze. Kada se rokovi nagomilaju, teško je proceniti koliko vremena za učenje zaista ostaje i kako ga podeliti između predmeta.

Studentski planer objedinjuje akademske i privatne obaveze u jednom kalendaru. Na osnovu rokova, potrebnih sati učenja i slobodnog vremena, aplikacija sama predlaže raspored učenja. Student predlog može da prihvati ili izmeni, a zatim prati koliko je od plana ostvario.

Aplikacija je namenjena studentima i biće na srpskom jeziku.

## Funkcionalnosti

### Korisnički nalog
- Registracija, prijava i odjava
- Podešavanje dnevnog limita učenja i perioda dana u kojima korisnik želi da uči

### Predmeti i ispiti
- Dodavanje, izmena, brisanje i pregled predmeta
- Evidencija ispita i kolokvijuma, sa datumom, težinom i procenjenim brojem sati učenja

### Obaveze i aktivnosti
- Akademske obaveze, kao što su predavanja, projekti i domaći zadaci
- Privatne aktivnosti, kao što su posao i treninzi
- Aktivnosti koje se ponavljaju svake nedelje
- Podsetnici na telefonu

### Kalendar
- Dnevni i nedeljni prikaz svih obaveza i sesija učenja
- Početni ekran sa pregledom dana i narednih rokova

### Planiranje učenja
- Ručno dodavanje sesija učenja
- Automatsko raspoređivanje sesija u slobodne termine
- Izmena predloženog plana pre prihvatanja
- Novi raspored kada korisnik propusti sesiju
- Upozorenje kada nema dovoljno slobodnog vremena do ispita

### Praćenje napretka
- Evidencija stvarno utrošenog vremena po sesiji
- Poređenje planiranih i ostvarenih sati po predmetu
- Grafički prikaz učenja po nedeljama

## Automatsko planiranje

Raspored pravi algoritam razvijen u okviru ovog rada, bez oslanjanja na eksterne AI servise.

1. Na osnovu obaveza i podešavanja korisnika pronalazi slobodne termine.
2. Za svaki ispit računa koliko je sati učenja dnevno potrebno do roka.
3. Raspoređuje sesije tako da prednost imaju predmeti sa bližim rokom i više preostalih sati. Težina predmeta odlučuje kada su prioriteti izjednačeni.
4. Proverava da se sesije ne preklapaju sa obavezama i da dnevni limit nije prekoračen.
5. Prikazuje predlog, ili upozorava korisnika ako ciljeve nije moguće ispuniti u raspoloživom vremenu.

Algoritam će biti upoređen sa jednostavnim ravnomernim raspoređivanjem na više test scenarija. Meriće se broj raspoređenih sati, ispunjenost ciljeva pre roka i ravnomernost opterećenja po danima.

## Tehnologije

| Deo sistema | Tehnologije |
| --- | --- |
| Mobilna aplikacija | React Native, Expo, TypeScript |
| Backend | Java, Spring Boot, Spring Security (JWT), Spring Data JPA |
| Baza podataka | SQL Server, Flyway |
| Komunikacija | REST API, JSON |

## Arhitektura

```text
Mobilna aplikacija (React Native)
              |
          REST API
              |
     Backend (Spring Boot)
     - poslovna logika
     - algoritam za planiranje
              |
   Baza podataka (SQL Server)
```

## Plan razvoja

- [ ] Model baze podataka i skice ekrana
- [ ] Registracija, prijava i upravljanje predmetima
- [ ] Ispiti, obaveze i aktivnosti koje se ponavljaju
- [ ] Kalendar i početni ekran
- [ ] Ručno i automatsko planiranje učenja
- [ ] Praćenje napretka, statistika i podsetnici
- [ ] Testiranje i evaluacija algoritma

## Moguća proširenja

- Zadavanje plana učenja slobodnim tekstom uz pomoć AI modela
- Podrška za učenike srednjih škola
- Sinhronizacija sa Google kalendarom