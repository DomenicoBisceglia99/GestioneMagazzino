# GestioneMagazzino

# Warehouse Management System (WMS) -- Documentazione Funzionale

**Responsabile Progetto:** Responsabile Tecnico\
**Sviluppatore assegnato:** Tu\
**Tecnologie richieste:** Java 17+, Spring Boot, Spring MVC, Spring
Security, Spring Data JPA, Thymeleaf, Bootstrap, MySQL, Maven.

------------------------------------------------------------------------

## 🎯 Obiettivo del Progetto

Realizzare un'applicazione web per la gestione del magazzino aziendale,
che permetta di:

-   Registrare prodotti e categorie\
-   Gestire fornitori\
-   Creare e monitorare ordini di acquisto\
-   Tenere traccia di entrate e uscite di magazzino\
-   Visualizzare le giacenze aggiornate tramite calcolo dei movimenti\
-   Permettere accessi differenziati (ADMIN / OPERATOR)

------------------------------------------------------------------------

## 🧩 1. Requisiti di Sicurezza e Ruoli

### Ruoli

#### 👤 ADMIN

-   Gestisce utenti
-   Gestisce prodotti, categorie, fornitori
-   Può modificare o cancellare qualsiasi movimento
-   Gestisce ordini di acquisto
-   Accede a tutte le sezioni e report

#### 👤 OPERATOR

-   Registra movimenti IN/OUT
-   Visualizza prodotti e giacenze
-   Può creare ordini
-   Non può eliminare prodotti o utenti

------------------------------------------------------------------------

## 🧩 2. Modulo Anagrafiche

### 2.1 Prodotti

Ogni prodotto ha: - nome\
- SKU unico\
- categoria\
- fornitore\
- quantità minima\
- data creazione

La quantità disponibile NON è salvata nel DB, ma ricalcolata dai
movimenti.

### 2.2 Categorie

Usate per raggruppare i prodotti.

### 2.3 Fornitori

Archivio fornitori con dati di contatto.

------------------------------------------------------------------------

## 🧩 3. Gestione Movimenti di Magazzino

Un movimento rappresenta un'entrata (IN) o uscita (OUT) di merce.

Campo chiave:

    movement_type = IN | OUT

La quantità corrente:

    SUM(IN) - SUM(OUT)

### Regole

-   Un OUT non può portare sotto zero
-   Solo ADMIN può forzare movimenti speciali

------------------------------------------------------------------------

## 🧩 4. Gestione Ordini di Acquisto

### Stati ordine:

-   CREATED\
-   SENT\
-   RECEIVED\
-   CANCELLED

### Logica principale

Quando un ordine passa a **RECEIVED**, per ogni riga si crea
automaticamente un movimento **IN**.

------------------------------------------------------------------------

## 🧩 5. Dashboard e Reporting

Dashboard ADMIN deve mostrare: - totale prodotti - prodotti sotto
scorta - valore ultimi ordini - movimenti recenti

------------------------------------------------------------------------

## 🧩 6. UI

Requisiti front-end: - Bootstrap - Thymeleaf - Navbar con gestione
ruoli - CRUD semplici e puliti

------------------------------------------------------------------------

## 🧩 7. Workflow Principale

1.  ADMIN crea categorie, fornitori e prodotti\
2.  OPERATOR registra movimenti OUT\
3.  OPERATOR/ADMIN crea un ordine\
4.  Ordine → RECEIVED\
5.  Vengono generati movimenti IN\
6.  Scorte aggiornate dinamicamente\
7.  Dashboard aggiornata

------------------------------------------------------------------------

## 🧩 8. Validazioni

-   SKU unico\
-   OUT non può andare sotto zero\
-   RECEIVED non può tornare a CREATED\
-   Categoria con prodotti → non eliminabile\
-   Fornitore con ordini → non eliminabile\
-   ADMIN non può eliminare se stesso

------------------------------------------------------------------------

## 🧩 9. Output Richiesti

-   Codice Spring Boot completo\
-   Struttura Maven\
-   Entità + Repository + Servizi\
-   Controller REST/MVC\
-   Template Thymeleaf\
-   Script SQL\
-   README con istruzioni
