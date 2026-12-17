# ProvinciaTrentoHotel

Applicazione web **ASP.NET Core MVC (.NET 8)** per la consultazione e la ricerca delle strutture alberghiere della **Provincia Autonoma di Trento**, basata sugli Open Data esposti tramite servizio **OData** (`datiopen.it`) e dotata di un **Servizio Web SOAP** integrato tramite **SoapCore**.

---

## Indice

- [Descrizione](#descrizione)
- [Funzionalità principali](#funzionalità-principali)
- [Architettura](#architettura)
- [Tecnologie utilizzate](#tecnologie-utilizzate)
- [Struttura del progetto](#struttura-del-progetto)
- [Prerequisiti](#prerequisiti)
- [Configurazione](#configurazione)
- [Installazione e avvio in locale](#installazione-e-avvio-in-locale)
- [Endpoint dell'applicazione](#endpoint-dellapplicazione)
  - [Interfaccia Web (MVC)](#interfaccia-web-mvc)
  - [Servizio Web SOAP](#servizio-web-soap)
- [Modello dati](#modello-dati)
- [Deploy su Microsoft Azure](#deploy-su-microsoft-azure)
- [Autori](#autori)
- [Licenza](#licenza)

---

## Descrizione

**ProvinciaTrentoHotel** nasce come progetto per il corso di *Programmazione Cloud* (UNICAM). L'applicazione interroga in tempo reale il dataset pubblico delle strutture alberghiere della Provincia Autonoma di Trento attraverso l'endpoint OData di **DatiOpen**, elabora le risposte XML (AtomPub) con gestione della paginazione e mette a disposizione i dati sia tramite un'interfaccia web interattiva sia attraverso un endpoint SOAP standard (WSDL).

---

## Funzionalità principali

- **Elenco completo degli hotel**: visualizzazione tabellare di tutte le strutture alberghiere della Provincia Autonoma di Trento (comune, denominazione e tipologia).
- **Ricerca per comune**: selezione del comune tramite menu a tendina popolato dinamicamente e ordinato alfabeticamente (con caching in memoria dell'elenco dei comuni e gestione dei nomi contenenti apostrofi).
- **Scheda di dettaglio struttura**: consultazione di tutte le informazioni di una struttura selezionata tramite Partita IVA (indirizzo, categoria, contatti, tipologia di servizio, altitudine, posti letto, ecc.).
- **Geolocalizzazione su mappa interattiva**: visualizzazione della posizione dell'hotel tramite **Leaflet** e **OpenStreetMap**, con geocoding lato client via **Nominatim** e strategia di fallback progressivo (`Indirizzo + Frazione + Comune` → `Frazione + Comune` → `Comune`).
- **Servizio Web SOAP**: esposizione delle funzionalità di interrogazione (elenco completo e ricerca per comune) tramite contratto WSDL accessibile da client esterni (es. SoapUI, Postman, client WCF).
- **Integrazione OData ottimizzata**: gestione automatica della paginazione (`$skip`, `$top`, pagina da 520 record), filtraggio lato sorgente (`$filter`), proiezione campi (`$select`) e riutilizzo di un'istanza condivisa di `HttpClient`.

---

## Architettura

```mermaid
flowchart LR
    User["Utente (Browser)"] -->|HTTP/HTTPS| MVC["ASP.NET Core MVC\n(HomeController + Razor Views)"]
    SoapClient["Client SOAP\n(es. SoapUI)"] -->|SOAP/XML| SOAP["Servizio SOAP\n(SoapCore - /ServizioHotelProvinciaTrento.wsdl)"]

    MVC --> DataLayer["FunzioniDatiHotell\n(FunzioneInterrogazioneDati)"]
    SOAP --> DataLayer

    DataLayer -->|OData HTTP GET / XML Atom| DatiOpen["DatiOpen.it\n(Open Data Provincia di Trento)"]
    User -->|Geocoding + Tile mappa| OSM["Nominatim & OpenStreetMap\n(via Leaflet.js)"]
```

---

## Tecnologie utilizzate

| Ambito | Tecnologia / Libreria |
| :--- | :--- |
| **Runtime & Framework** | .NET 8.0, ASP.NET Core MVC (Razor Views) |
| **Linguaggio** | C# |
| **Servizio SOAP** | [SoapCore](https://github.com/DigDes/SoapCore) (`1.2.1.4`) con `XmlSerializer` |
| **Accesso ai dati esterni** | `HttpClient`, `System.Xml.Linq` (`XDocument`), OData (`$filter`, `$select`, `$top`, `$skip`) |
| **Frontend & Mappe** | HTML5, CSS3, Bootstrap, jQuery, [Leaflet 1.9.4](https://leafletjs.com/), OpenStreetMap / Nominatim |
| **Cloud / Deploy** | Microsoft Azure App Service (Windows, regione `italynorth`) |

---

## Struttura del progetto

```text
progetto-cloud-unicam/
├── Controllers/
│   └── HomeController.cs                  # Controller MVC (Home, ElencoHotel, RicercaHotelComune, DettagliHotel)
├── FunzioniDatiHotell/
│   ├── Modelli/
│   │   └── Hotel.cs                       # Modello dati della struttura alberghiera
│   ├── FunzioneInterrogazioneDati.cs      # Client OData, paginazione, parsing XML e cache dei comuni
│   └── FunzioniDatiHotell.csproj          # Progetto libreria dati (.NET 8)
├── Models/
│   └── ErrorViewModel.cs                  # Modello per la gestione degli errori MVC
├── Properties/
│   ├── launchSettings.json                # Profili di avvio locale (HTTP, HTTPS, IIS Express)
│   └── ServiceDependencies/               # Profilo ARM per il deploy su Azure App Service
├── ViewModels/
│   ├── HomeElencoHotelViewModel.cs        # ViewModel per l'elenco completo degli hotel
│   ├── HomeRicercaHotelComuneViewModel.cs # ViewModel per ricerca per comune e dropdown comuni
│   └── HomeDettagliHotelViewModel.cs      # ViewModel per la scheda dettaglio hotel
├── Views/
│   ├── Home/
│   │   ├── Index.cshtml                   # Home page
│   │   ├── ElencoHotel.cshtml             # Tabella completa degli hotel
│   │   ├── RicercaHotelComune.cshtml      # Form di ricerca per comune e risultati
│   │   └── DettagliHotel.cshtml           # Dettagli hotel + mappa Leaflet/OpenStreetMap
│   └── Shared/                            # Layout condiviso e vista Error
├── WSSoap/
│   └── ServizioHotelProvinciaTrento.cs    # Interfaccia [ServiceContract] e implementazione SOAP
├── wwwroot/                               # Risorse statiche (CSS, JS, Bootstrap, jQuery)
├── Program.cs                             # Entry point, DI, routing MVC ed endpoint SOAP
├── appsettings.json                       # Configurazione applicazione (URL base OData)
├── ProvinciaTrentoHotel.csproj            # Progetto Web ASP.NET Core (.NET 8)
├── ProvinciaTrentoHotel.sln               # Soluzione Visual Studio
└── LICENSE.txt                            # Licenza MIT
```

---

## Prerequisiti

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Connessione a Internet attiva (necessaria per interrogare il servizio OData `datiopen.it` e caricare mappa/geocoding da OpenStreetMap e Leaflet CDN)
- IDE opzionale: Visual Studio 2022, JetBrains Rider o Visual Studio Code

---

## Configurazione

L'endpoint base del servizio OData è configurato in `appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "DatiOpen": {
    "HotelApiBaseUri": "http://www.datiopen.it/ODataProxy/MdData('8fbb00cb-943e-4141-8e7e-758d6c292778@datiopen')/DataRows"
  },
  "AllowedHosts": "*"
}
```

> **Nota:** la chiave `DatiOpen:HotelApiBaseUri` è obbligatoria. Se assente o vuota, l'applicazione solleva una `InvalidOperationException` all'avvio (`Program.cs`).

---

## Installazione e avvio in locale

1. **Clonare il repository:**
   ```bash
   git clone https://github.com/AngeloAlbanesi/progetto-cloud-unicam.git
   cd progetto-cloud-unicam
   ```

2. **Ripristinare le dipendenze e compilare il progetto:**
   ```bash
   dotnet restore ProvinciaTrentoHotel.csproj
   dotnet build ProvinciaTrentoHotel.csproj
   ```

3. **Avviare l'applicazione:**
   ```bash
   dotnet run --project ProvinciaTrentoHotel.csproj
   ```
   Oppure specificando il profilo HTTPS:
   ```bash
   dotnet run --project ProvinciaTrentoHotel.csproj --launch-profile https
   ```

4. **Aprire l'applicazione nel browser** agli indirizzi configurati in `Properties/launchSettings.json`:
   - **HTTP:** `http://localhost:5071`
   - **HTTPS:** `https://localhost:7133`

---

## Endpoint dell'applicazione

### Interfaccia Web (MVC)

| Route | Metodo | Descrizione |
| :--- | :--- | :--- |
| `/` o `/Home/Index` | `GET` | Pagina iniziale con accesso alle funzionalità principali |
| `/Home/ElencoHotel` | `GET` | Visualizza l'elenco completo di tutte le strutture alberghiere |
| `/Home/RicercaHotelComune` | `GET` | Mostra il modulo di ricerca popolato con tutti i comuni disponibili |
| `/Home/RicercaHotelComune` | `POST` | Restituisce gli hotel presenti nel comune selezionato (`InputComune`) |
| `/Home/DettagliHotel` | `GET` / `POST` | Mostra i dettagli completi e la mappa dell'hotel identificato dal parametro `pIva` |

### Servizio Web SOAP

Il servizio SOAP è esposto tramite **SoapCore** (`SoapSerializer.XmlSerializer`) al seguente percorso:

- **Endpoint & WSDL:** `/ServizioHotelProvinciaTrento.wsdl`
  - Esempio locale: `https://localhost:7133/ServizioHotelProvinciaTrento.wsdl`

#### Operazioni esposte (`IServizioHotelProvinciaTrento`)

| Operazione | Parametri | Valore di ritorno | Descrizione |
| :--- | :--- | :--- | :--- |
| `DaiElencoHotel` | Nessuno | `Hotel[]` | Restituisce l'elenco completo delle strutture alberghiere |
| `RicercaHotelPerComune` | `string comune` | `Hotel[]` | Restituisce gli hotel situati nel comune indicato |

#### Esempio di chiamata SOAP (`RicercaHotelPerComune`)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:tem="http://tempuri.org/">
   <soapenv:Header/>
   <soapenv:Body>
      <tem:RicercaHotelPerComune>
         <tem:comune>TRENTO</tem:comune>
      </tem:RicercaHotelPerComune>
   </soapenv:Body>
</soapenv:Envelope>
```

---

## Modello dati

Ogni struttura restituita dal livello dati e dal servizio SOAP è rappresentata dalla classe `FunzioniDatiHotell.Modelli.Hotel`:

| Proprietà C# | Campo OData sorgente | Descrizione |
| :--- | :--- | :--- |
| `PartitaIva` | `Ccpartita_iva_1140518421` | Partita IVA della struttura |
| `Comune` | `Cccomune_608711150` | Comune in cui si trova l'hotel |
| `DenominazioneStruttura` | `Ccdenominazione1291548260` | Nome della struttura alberghiera |
| `Tipologia` | `Cctipologia_alb1238256790` | Tipologia alberghiera |
| `Categoria` | `Cccategoria_709124048` | Categoria / classificazione (stelle) |
| `Indirizzo` | `Ccindirizzo_1322096747` | Indirizzo stradale |
| `Frazione` | `Ccfrazione_182197691` | Frazione o località |
| `CAP` | `Cccap_3047567` | Codice di Avviamento Postale |
| `Telefono` | `Cctelefono_90134615` | Numero di telefono |
| `FAX` | `Ccfax_3050458` | Numero di fax |
| `IndirizzoPostaElettronica` | `Ccindirizzo_pos1351423458` | Indirizzo email |
| `TipologiaServizio` | `Cctipologia_serv481601159` | Tipologia di servizio offerto |
| `Altitudine` | `Ccaltitudine_1110206336` | Altitudine della struttura |
| `NumeroPostiletto` | `Ccnumero_posti_1304069088` | Numero totale di posti letto |

Eventuali campi mancanti nel documento XML vengono valorizzati con `"Sconosciuto"`.

---

## Deploy su Microsoft Azure

Il progetto include il profilo ARM per il provisioning e il deploy su **Microsoft Azure App Service** in `Properties/ServiceDependencies/ProvinciaTrentoHotel20250407170345 - Web Deploy/profile.arm.json`:

- **Risorsa:** `Microsoft.Web/sites` (`ProvinciaTrentoHotel20250407170345`)
- **Regione:** `italynorth`
- **App Service Plan:** Standard `S1` (Windows, stack `dotnetcore`)
- **Sicurezza:** `httpsOnly: true`, Managed Identity (`SystemAssigned`)

---

## Autori

Progetto sviluppato da:

- **Angelo Albanesi**
- **Paolo Campanari**
- **Riccardo Albanesi**

---

## Licenza

Questo progetto è distribuito sotto licenza **MIT**. Consulta il file [LICENSE.txt](LICENSE.txt) per maggiori dettagli.
