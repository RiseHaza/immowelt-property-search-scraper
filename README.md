[Immowelt Property Search Scraper](https://apify.com/ecomscrape/immowelt-property-search-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# Guide (English version)

## **Professional Immowelt.de Real Estate Data Extraction Solution**

Immowelt.de stands as Germany's second-largest real estate platform, attracting over 9 million monthly visits and serving as a crucial hub for property seekers and real estate professionals. The platform offers comprehensive listings for properties across Germany and Austria, including apartments, houses, and commercial real estate for both rental and purchase. In today's competitive real estate market, accessing and analyzing large volumes of property data efficiently has become essential for investors, agents, market researchers, and property developers who need to make informed decisions quickly.

The challenge of manually browsing through thousands of property listings to gather market insights, compare prices, or identify investment opportunities is time-consuming and prone to human error. This is where automated data extraction becomes invaluable, enabling professionals to process vast amounts of real estate information systematically and efficiently.

## Comprehensive Property Data Extraction Solution

The Immowelt.de Property Search Scraper is a sophisticated tool designed to automate the extraction of real estate data from one of Germany's most prominent property platforms. This scraper streamlines the extraction of real estate data, including property details, prices, square footage, and location insights, providing structured information that supports strategic decision-making in the real estate industry.

This professional-grade scraper excels at processing multiple property listing pages simultaneously, handling various property types including residential apartments, houses, commercial spaces, and auction properties. The tool is engineered to respect website protocols while efficiently gathering comprehensive property information that would typically require hours of manual research.

The scraper serves multiple user groups including real estate investors seeking market analysis data, property agents requiring competitive intelligence, market researchers conducting regional studies, and developers identifying potential acquisition targets. Its automated approach ensures consistent data quality and eliminates the tedious manual process of collecting property information.

## Input Configuration and Requirements

Example url 1: [https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3](https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3)

Example url 2: [https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3,AD08DE6543](https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3,AD08DE6543)

Example url 3: [https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD08DE8308&order=Default&m=homepage_new_search_classified_search_result](https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD08DE8308&order=Default&m=homepage_new_search_classified_search_result)

Example Screenshot of property list by query page:

![](https://images.apifyusercontent.com/abZUQOdJRyNvkyf1QzU9_jpLRxjLoLBN38pIP5izc-M/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9IY2ZENXl0L1NjcmVlbnNob3QtZnJvbS0yMDI1LTA3LTE5LTAwLTMwLTQxLnBuZw.webp)

### Input Format

The scraper accepts configuration through a JSON object with several key parameters:

#### Scrape with URLs:

```
{
  "max_retries_per_url": 2, // Maximum number of retry attempts for each URL if scraping fails
  "proxy": { // Proxy configuration to avoid bot detection
    "useApifyProxy": false
  },
  "max_items_per_url": 20, // Limit the number of items to scrape per URL
  "urls": [ 
    "https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3"
    // Add URLs of property list pages you want to scrape
  ],
  "ignore_url_failures": true // Continue scraping even if some URLs fail
}
```

**The `urls` parameter**: Add the URLs of the property list pages you want to scrape. You can paste URLs one by one, or use the Bulk edit section to add a prepared list.

**The `ignore_url_failures` parameter**: If set to `true`, the scraper will continue running even if some URLs fail to be scraped after the maximum number of retries is reached. This ensures that one problematic URL doesn't stop your entire scraping job.

*When you provide a list of URLs for scraping, all options in the "Scrape with search filters" section will be disabled. The system will only collect data from the URLs you specified.*

#### Scrape with Search Filters:

```
{
  "max_retries_per_url": 2, // Maximum number of retry attempts for each search request
  "proxy": { // Proxy configuration to avoid bot detection
    "useApifyProxy": false
  },
  "max_items_per_url": 20, // Total number of items you want to scrape
  "location": "AD04DE3", // Location to search for properties
  "operation_type": "Buy,Buy_Auction,Compulsory_Auction", // Filter by operation type
  "property_type": "House,Apartment", // Filter by property type
  "min_price": 100000, // Minimum price filter
  "max_price": 500000, // Maximum price filter
  "min_space": 50, // Minimum living space in m²
  "max_space": 150, // Maximum living space in m²
  "min_rooms": "2", // Minimum number of rooms
  "max_rooms": "4", // Maximum number of rooms
  "min_plot_space": 100, // Minimum plot space in m²
  "max_plot_space": 1000, // Maximum plot space in m²
  "sort_by": "PriceAsc", // Sort properties by specific criteria
  "page": 1 // Starting page number for search results
}
```

**The `location` parameter**: Enter the location to search for items. Go to the website, choose a location and start search, copy the location value from URL (locations param) and paste here. For example, from URL `https://www.immowelt.de/classified-search?locations=AD04DE3&distributionTypes=Buy%2CBuy_Auction%2CCompulsory_Auction&estateTypes=House%2CApartment`, the correct location is `AD04DE3`.

**The `operation_type` parameter**: Filter properties by operation type:

- `"Buy,Buy_Auction,Compulsory_Auction"` - Buy
- `"Rent"` - Rent

**The `property_type` parameter**: Filter properties by property type:

- `"House,Apartment"` - House or apartment
- `"House"` - House
- `"Apartment"` - Apartment
- `"Senior"` - Senior residences
- `"Building"` - Apartment building
- `"Plot"` - Property
- `"Parking"` - Parking
- `"Miscellaneous"` - Miscellaneous

**The `min_price` parameter**: Filter properties by minimum price.

**The `max_price` parameter**: Filter properties by maximum price.

**The `min_space` parameter**: Filter properties by minimum living space (in m²).

**The `max_space` parameter**: Filter properties by maximum living space (in m²).

**The `min_rooms` parameter**: Filter properties by minimum number of rooms. Available values: `""` (No matter), `"1"`, `"1.5"`, `"2"`, `"2.5"`, `"3"`, `"3.5"`, `"4"`, `"4.5"`, `"5"`, `"6"`, `"7"`, `"8"`, `"9"`, `"10"`, `"11"`, `"12"`, `"13"`, `"14"`, `"15"`.

**The `max_rooms` parameter**: Filter properties by maximum number of rooms. Available values: `""` (No matter), `"1"`, `"1.5"`, `"2"`, `"2.5"`, `"3"`, `"3.5"`, `"4"`, `"4.5"`, `"5"`, `"6"`, `"7"`, `"8"`, `"9"`, `"10"`, `"11"`, `"12"`, `"13"`, `"14"`, `"15"`.

**The `min_plot_space` parameter**: Filter properties by minimum plot space (in m²).

**The `max_plot_space` parameter**: Filter properties by maximum plot space (in m²).

**The `sort_by` parameter**: Sort properties by various criteria:

- `""` - Relevance
- `"DateDesc"` - Date (newest first)
- `"PriceAsc"` - Price (low to high)
- `"PriceDesc"` - Price (high to low)
- `"PricePerSquareMeterAsc"` - Price per square meter (low to high)
- `"PricePerSquareMeterDesc"` - Price per square meter (high to low)
- `"NumberOfRoomsAsc"` - Number of rooms (low to high)
- `"NumberOfRoomsDesc"` - Number of rooms (high to low)
- `"SpaceAsc"` - Space (low to high)
- `"SpaceDesc"` - Space (high to low)

**The `page` parameter**: Specify the page number to start scraping from, useful for continuing interrupted scrapes or targeting specific result ranges.

*When using search filters for scraping, you need to leave the `urls` field empty in the "Scrape with URLs" configuration.*

#### General Options:

**The `max_items_per_url` parameter**: Limit the number of items per URL or search filters you want to scrape. The default value is 20, providing a manageable batch size while allowing for comprehensive data collection.

**The `max_retries_per_url` parameter**: Limit the number of retries for each URL or search filters if the scrape is detected as a bot or the page fails to load. The default value is 2, providing a good balance between thoroughness and efficiency.

**The `proxy` parameter**: Proxy configuration is essential for maintaining anonymity and avoiding detection. Select proxies to be used by your scraper.

### Output Data Structure and Field Meanings

You get the output from the Immowelt.de Property Search Scraper stored in a tab. The following is an example of the Information Fields collected after running the Actor.

```
[ // List of property information
  {
    "id": "d3123c2f-f038-40a5-a785-92217b2ed211",
    "url": "https://www.immowelt.de/expose/d3123c2f-f038-40a5-a785-92217b2ed211?ln=classified_search_results&serp_view=list&search=distributionTypes%3DBuy%2CBuy_Auction%2CCompulsory_Auction%26estateTypes%3DHouse%2CApartment%26locations%3DAD04DE3&m=classified_search_results_classified_classified_detail_XL",
    "title": "Einfamilienhaus zum Kauf",
    "description": "Dieses architektonisch markante Gebäude in Oldenburg vereint Wohnen und Arbeiten/Hobby unter einem Dach und fällt durch seine außergewöhnliche Gestaltung auf, die an die Form eines Hausbootes erinner...",
    "image_urls": [
      "https://mms.immowelt.de/9/1/c/c/91cc3fb6-81db-481d-989b-3a4d38bd302f.jpg?ci_seal=54d9310df5e5b637cec98c21f1a19b7218cdaf5e&w=626",
      "https://mms.immowelt.de/3/c/2/4/3c246d30-7538-4f0d-bcdf-6e94eee8d2d0.jpg?ci_seal=a7d5926141d38a0b0d5f8cda9abc10aecb1e99a9&w=626",
      "https://mms.immowelt.de/3/7/4/9/37491ffb-bda5-4693-a23a-2050ce5c2660.jpg?ci_seal=21a59a77eec8433f0d7ec68538abd4def75c8971&w=626",
      "https://mms.immowelt.de/1/7/6/d/176d0873-9d60-4552-b6a7-6960b3c8995d.jpg?ci_seal=d585a0db65ee4f4917d38f8b8ec1c2796dad09ee&w=626"
    ],
    "address": "Schützenhofstraße 80, Lustgarten, Oldenburg (26135)",
    "price": "429900 €",
    "price_per_unit": "5.374 €/m²",
    "rate_ab_monat": "Ab 1.727 €/Monat finanzieren",
    "details": "4 Zimmer\n·\n80 m²\n·\n473 m² Grundstück",
    "seller": {
      "name": "Frau Desiree Strak",
      "logo": "https://mms.immowelt.de/3/c/0/f/3c0fa71e-3cd1-4cc4-ba23-6b8e4435510f.jpg?ci_seal=0b9a0887e52d7e6455b324e7bf01ea873adff678"
    },
    "from_url": "https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3&order=Default&m=homepage_new_search_classified_search_result"
  }, // ... Many other property details
]
```

The scraper generates comprehensive property records with structured data fields that provide complete property profiles for analysis and decision-making.

**Output Fields Detailed:**

- **ID**: Unique identifier for each property listing, essential for database management and avoiding duplicate entries during data processing
- **URL**: Direct link to the original property listing page, enabling easy access to additional details and images not captured in the structured data
- **Title**: Property headline as displayed on Immowelt.de, typically containing key selling points, property type, and location highlights
- **Description**: Comprehensive property description including features, amenities, condition details, and unique selling propositions provided by the seller
- **Image URLs**: Array of property photograph links, crucial for visual analysis, marketing materials, and property presentation
- **Address**: Complete property location information including street address, district, city, and postal code for geographical analysis
- **Price**: Listed property price in euros, fundamental for market analysis, valuation studies, and investment calculations
- **Price Per Unit**: Cost per square meter calculation, enabling standardized comparison across different property sizes and types
- **Rate (per Monat)**: Monthly rental rate for rental properties, essential for yield calculations and rental market analysis
- **Details**: Structured property specifications including room count, living space, lot size, year built, energy efficiency ratings, and special features
- **Seller**: Information about the property seller or listing agent, including contact details and seller type (private, agency, developer)

## Usage Guidelines and Best Practices

### Option 1: Implementation with URLs

#### Implementation Steps

1. **Configure Input Parameters**: Set up the JSON configuration with appropriate retry limits, proxy settings, and target URLs based on your specific research requirements
2. **Define Search Criteria**: Use Immowelt.de's advanced search features to create URLs targeting specific property types, locations, and price ranges
3. **Copy Search URLs**: Navigate to Immowelt.de, perform your desired property searches, and copy the resulting URLs into the `urls` array
4. **Execute Extraction**: Run the scraper with your configured parameters, monitoring progress and adjusting settings as needed
5. **Process Results**: Import the structured output data into your preferred analysis tools, databases, or visualization platforms

#### Optimization Tips

Configure proxy settings to match your target geographical region for optimal access and reduced detection risk. Set reasonable retry limits to balance thoroughness with efficiency, typically 2-3 retries per URL.

Limit items per URL based on your processing capacity and time constraints. For comprehensive market analysis, consider 20-50 items per URL. For quick overviews, 10-20 items may suffice. Monitor extraction speed and adjust accordingly.

Enable `ignore_url_failures` to ensure one problematic URL doesn't stop your entire scraping job. This is especially important when scraping multiple property search URLs simultaneously.

### Option 2: Implementation with Search Filters

#### Setting Up Search Criteria

Instead of manually creating URLs, use search filters to automatically generate property searches. This method is ideal for systematic property data collection across different criteria.

**Step 1: Configure Location**

- Go to Immowelt.de and perform a search to find the location code
- Copy the location value from the URL's `locations` parameter (e.g., `AD04DE3`)
- Paste this value into the `location` parameter in your configuration

**Step 2: Set Operation and Property Types**

- Choose `operation_type`: `"Buy,Buy_Auction,Compulsory_Auction"` for purchase properties or `"Rent"` for rental properties
- Select `property_type` based on your needs (e.g., `"House,Apartment"` for both, `"House"` for houses only, `"Apartment"` for apartments only)

**Step 3: Define Price Range**

- Set `min_price` and `max_price` to filter properties within your budget constraints
- Leave empty for no price restrictions

**Step 4: Configure Space Requirements**

- Use `min_space` and `max_space` to specify living area in m²
- Set `min_plot_space` and `max_plot_space` for properties with land (houses, plots)

**Step 5: Set Room Requirements**

- Configure `min_rooms` and `max_rooms` to filter by number of rooms
- Available values include whole numbers (1-15) and half-room increments (1.5, 2.5, etc.)

**Step 6: Apply Sorting and Pagination**

- Use `sort_by` to order results (by price, date, space, rooms, or price per m²)
- Set `page` to start from a specific result page

#### Best Practices for Filter-Based Scraping

**Location Strategy**: Test your location codes on Immowelt.de first to ensure they return expected results. Different location codes can represent cities, districts, or regions.

**Price Range Planning**: For comprehensive market coverage, run multiple scraping sessions with different price ranges rather than one large range. For example:

- Budget properties: €0-€200,000
- Mid-range properties: €200,000-€500,000
- Premium properties: €500,000+

**Property Type Segmentation**: When analyzing different property types, run separate sessions for each type rather than combining them. This makes data analysis clearer and helps identify type-specific trends.

**Room Configuration**: Be strategic with room filters:

- Studio/Small apartments: `min_rooms: "1"`, `max_rooms: "2"`
- Family homes: `min_rooms: "3"`, `max_rooms: "5"`
- Large properties: `min_rooms: "6"`, `max_rooms: "15"`

**Sorting Strategy**: Choose sorting based on your analysis goals:

- `"DateDesc"` for tracking new listings and market dynamics
- `"PriceAsc"` for finding best value properties
- `"PricePerSquareMeterAsc"` for investment analysis
- Leave empty for Immowelt's relevance-based ranking

**Space Filtering**: Combine living space and plot space filters effectively:

- For apartments: Focus on `min_space` and `max_space` only
- For houses: Use both living space and plot space filters
- For plots: Use `min_plot_space` and `max_plot_space` primarily

#### Data Validation and Quality Control

After extraction, verify that:

- Location codes in results match your `location` configuration
- Property types correspond to your `property_type` filter
- Prices fall within your `min_price` and `max_price` range
- Living spaces are between `min_space` and `max_space`
- Room counts match your `min_rooms` and `max_rooms` criteria
- Plot spaces (if applicable) align with configured ranges

#### Common Issue Resolution

**Location Code Errors**: If searches return no results, verify your location code by manually searching on Immowelt.de and copying the exact `locations` parameter from the URL.

**Price Filter Issues**: Ensure `min_price` is less than `max_price`. Invalid price ranges will cause the scraper to return no results.

**Room Number Format**: Use the exact string format for room numbers (e.g., `"2.5"` not `2.5`). Incorrect formats may cause filter failures.

**Empty Results**: If filters are too restrictive and return no properties, gradually relax constraints to find available listings. Start with broader filters and progressively narrow down.

**Proxy Configuration**: Configure proxy settings to match German locations for optimal access. Using German or European proxies reduces detection risk and ensures accurate pricing.

### General Optimization Tips

**Rate Limiting**: Handle rate limiting by implementing delays between requests and using quality proxy services. For large-scale operations, spread scraping sessions over time.

**Batch Processing**: For comprehensive market analysis, divide your search criteria into smaller batches. This improves reliability and makes it easier to track progress.

**Data Validation**: Implement validation procedures to check for:

- Duplicate property listings across different searches
- Missing or incomplete data fields
- Outlier prices or measurements that may indicate data errors

**Storage and Analysis**: Store extracted data with clear timestamps and search parameters. This helps with:

- Tracking market changes over time
- Identifying which filters produced the most relevant results
- Re-running specific searches if needed

**Monitoring**: Regularly monitor your scraping jobs and adjust parameters based on:

- Success rates and error patterns
- Data quality and completeness
- Extraction speed and efficiency
- Changes in Immowelt.de's website structure

## Business Applications and Strategic Value

### Time and Resource Efficiency

This automated approach empowers real estate professionals, investors, and analysts to conduct comprehensive market research and property analysis without the manual effort typically required for data collection. A task that might take weeks of manual research can be completed in hours, freeing professionals to focus on analysis and decision-making rather than data gathering.

### Practical Applications

Market analysis professionals can track pricing trends across different neighborhoods and property types, identifying emerging opportunities and market shifts. Real estate investors can quickly assess potential acquisition targets by comparing prices, yields, and property characteristics across multiple markets simultaneously.

Property developers can conduct feasibility studies by analyzing comparable properties, understanding local pricing structures, and identifying undervalued areas for development opportunities. Real estate agencies can maintain competitive intelligence by monitoring competitor listings, pricing strategies, and market positioning.

### Strategic Business Value

The structured data output enables sophisticated analysis including price per square meter calculations, yield analysis for rental properties, market trend identification, and geographical pricing patterns. This information supports strategic investment decisions, portfolio optimization, and market entry strategies with data-driven confidence.

## Conclusion

The Immowelt.de Property Search Scraper transforms manual property research into an automated, efficient process that delivers comprehensive market intelligence. This structured data supports strategic growth and informed decision-making in the real estate industry, making it an essential tool for professionals operating in the German property market.

Ready to revolutionize your real estate data collection? Start extracting valuable property insights from Germany's leading real estate platform today and gain the competitive advantage that comes with comprehensive, automated market intelligence.

# Einführung (deutsche Version)

## **Professionelle Immowelt.de Immobilien-Datenextraktionslösung**

Immowelt.de ist die zweitgrößte Immobilienplattform Deutschlands, zählt über 9 Millionen monatliche Besuche und dient als zentrale Anlaufstelle für Immobiliensuchende und Branchenprofis. Die Plattform bietet umfassende Immobilienanzeigen in Deutschland und Österreich – darunter Wohnungen, Häuser sowie Gewerbeimmobilien zur Miete und zum Kauf. Im heutigen, wettbewerbsintensiven Immobilienmarkt ist der effiziente Zugriff auf und die Analyse großer Mengen an Immobiliendaten unerlässlich für Investoren, Makler, Marktforscher und Projektentwickler, um schnell fundierte Entscheidungen treffen zu können.

Das manuelle Durchsuchen tausender Inserate zur Gewinnung von Marktkenntnissen, zum Preisvergleich oder zur Identifikation von Investitionschancen ist zeitaufwendig und fehleranfällig. Hier bietet die automatisierte Datenerfassung einen unschätzbaren Vorteil, da sie es Profis ermöglicht, große Mengen an Immobilieninformationen systematisch und effizient zu verarbeiten.

## Umfassende Lösung zur Immobilien-Datenextraktion

Der Immowelt.de Property Search Scraper ist ein hochentwickeltes Tool zur Automatisierung der Datenerfassung von Deutschlands bedeutender Immobilienplattform. Dieser Scraper optimiert die Extraktion von Immobiliendaten – einschließlich Objektinformationen, Preise, Wohnfläche und Standortdaten – und liefert strukturierte Informationen, die strategische Entscheidungen in der Immobilienbranche unterstützen.

Dieser Scraper auf Profi-Niveau verarbeitet mehrere Objektlisten parallel und eignet sich für verschiedene Immobilientypen wie Wohnungen, Häuser, Gewerbeobjekte sowie Zwangsversteigerungen. Das Tool ist darauf ausgelegt, Website-Protokolle zu respektieren und gleichzeitig umfassende Immobiliendaten effizient zu sammeln, die ansonsten stundenlange manuelle Recherche erfordern würden.

Der Scraper adressiert unterschiedliche Nutzergruppen, darunter Immobilieninvestoren zur Marktanalyse, Vermittler für Wettbewerbsanalysen, Marktforscher für regionale Studien sowie Entwickler, die gezielt nach Akquisitionsobjekten suchen. Der automatisierte Ansatz sichert gleichbleibende Datenqualität und beseitigt den zeitraubenden manuellen Rechercheprozess.

## Eingabekonfiguration und Anforderungen

Beispiel-URL 1: [https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3](https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3)

Beispiel-URL 2: [https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3,AD08DE6543](https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3,AD08DE6543)

Beispiel-URL 3: [https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD08DE8308&order=Default&m=homepage_new_search_classified_search_result](https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD08DE8308&order=Default&m=homepage_new_search_classified_search_result)

Beispiel-Screenshot einer Immobilienliste nach Suchabfrage:

![](https://images.apifyusercontent.com/abZUQOdJRyNvkyf1QzU9_jpLRxjLoLBN38pIP5izc-M/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9IY2ZENXl0L1NjcmVlbnNob3QtZnJvbS0yMDI1LTA3LTE5LTAwLTMwLTQxLnBuZw.webp)

### Struktur des Eingabeformats

Der Scraper akzeptiert eine Konfiguration im JSON-Format, welche die präzise Steuerung des Extraktionsprozesses ermöglicht. Die Eingabestruktur ist auf Flexibilität und Skalierbarkeit ausgelegt und erlaubt es, Extraktionsparameter individuell an spezifische Anforderungen anzupassen.

```
{
  "max_retries_per_url": 2, // Maximum waiting time when accessing the links you provided.
  "proxy": { // Add a proxy to ensure that during the data collection process, you are not detected as a bot.
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "SG" // You should choose an Country that coincides with the Country you want to collect data from
  },
  "max_items_per_url": 20,
  "urls": [ // Links to property list by query pages.
    "https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3",
    "https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3,AD08DE6543",
    "https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD08DE8308&order=Default&m=homepage_new_search_classified_search_result"
  ]
}
```

**Erläuterung der Eingabeparameter:**

- **max_retries_per_url**: Steuert die Anzahl der Wiederholungsversuche bei fehlgeschlagenen Anfragen und sichert so die Verlässlichkeit beim Zugriff auf Immobilienseiten.
- **Proxy-Konfiguration**: Unverzichtbar, um eine Bot-Erkennung zu verhindern und einen stabilen Zugriff auf die Plattform zu gewährleisten.
- **max_items_per_url**: Begrenzung der pro Suchseite extrahierten Immobilien, ermöglicht eine gezielte und kontrollierte Datensammlung.
- **URLs-Array**: Enthält spezifische Immowelt.de-Suchergebnis-Links mit gewünschten Objekteigenschaften, Standorten und Preisspannen.

Das URL-Format unterstützt eine Vielzahl von Suchparametern wie Immobilientypen (Wohnungen, Häuser), Transaktionstypen (Kauf, Miete, Auktion), spezifische Regionen via Immowelt-Location-Codes sowie Preisspannen – wodurch eine gezielte und segmentierte Datenerhebung nach Marktsegmenten oder geografischen Kriterien möglich wird.

### Struktur und Bedeutung der Ausgabedaten

Sie erhalten die Ausgabe des Immowelt.de Property Search Scrapers als Tabellendokument. Nachfolgend ein Beispiel für die nach Ausführung des Actors gesammelten Informationsfelder:

```
[ // Liste von Immobilieninformationen
  {
    "id": "d3123c2f-f038-40a5-a785-92217b2ed211",
    "url": "https://www.immowelt.de/expose/d3123c2f-f038-40a5-a785-92217b2ed211?ln=classified_search_results&serp_view=list&search=distributionTypes%3DBuy%2CBuy_Auction%2CCompulsory_Auction%26estateTypes%3DHouse%2CApartment%26locations%3DAD04DE3&m=classified_search_results_classified_classified_detail_XL",
    "title": "Einfamilienhaus zum Kauf",
    "description": "Dieses architektonisch markante Gebäude in Oldenburg vereint Wohnen und Arbeiten/Hobby unter einem Dach und fällt durch seine außergewöhnliche Gestaltung auf, die an die Form eines Hausbootes erinner...",
    "image_urls": [
      "https://mms.immowelt.de/9/1/c/c/91cc3fb6-81db-481d-989b-3a4d38bd302f.jpg?ci_seal=54d9310df5e5b637cec98c21f1a19b7218cdaf5e&w=626",
      "https://mms.immowelt.de/3/c/2/4/3c246d30-7538-4f0d-bcdf-6e94eee8d2d0.jpg?ci_seal=a7d5926141d38a0b0d5f8cda9abc10aecb1e99a9&w=626",
      "https://mms.immowelt.de/3/7/4/9/37491ffb-bda5-4693-a23a-2050ce5c2660.jpg?ci_seal=21a59a77eec8433f0d7ec68538abd4def75c8971&w=626",
      "https://mms.immowelt.de/1/7/6/d/176d0873-9d60-4552-b6a7-6960b3c8995d.jpg?ci_seal=d585a0db65ee4f4917d38f8b8ec1c2796dad09ee&w=626"
    ],
    "address": "Schützenhofstraße 80, Lustgarten, Oldenburg (26135)",
    "price": "429900 €",
    "price_per_unit": "5.374 €/m²",
    "rate_ab_monat": "Ab 1.727 €/Monat finanzieren",
    "details": "4 Zimmer\n·\n80 m²\n·\n473 m² Grundstück",
    "seller": {
      "name": "Frau Desiree Strak",
      "logo": "https://mms.immowelt.de/3/c/0/f/3c0fa71e-3cd1-4cc4-ba23-6b8e4435510f.jpg?ci_seal=0b9a0887e52d7e6455b324e7bf01ea873adff678"
    },
    "from_url": "https://www.immowelt.de/classified-search?distributionTypes=Buy,Buy_Auction,Compulsory_Auction&estateTypes=House,Apartment&locations=AD04DE3&order=Default&m=homepage_new_search_classified_search_result"
  } // ... viele weitere Objektdetails
]
```

Der Scraper erzeugt umfassende Objektdatensätze mit strukturierten Datenfeldern, die vollständige Objektprofile für Analysen und Entscheidungen liefern.

**Details zu den Ausgabefeldern:**

- **ID**: Eindeutiger Identifikator für jede Immobilienanzeige, zur Verwaltung in Datenbanken und zur Vermeidung von Duplikaten im Datenprozess
- **URL**: Direktlink zur Originalanzeige, ermöglicht einfachen Zugriff auf weitere Details und Bilder, die nicht im strukturierten Datensatz enthalten sind
- **Titel**: Überschrift der Immobilie wie sie auf Immowelt.de erscheint, enthält oft wichtige Verkaufsargumente, Objektart und Standort-Highlights
- **Beschreibung**: Umfassende Immobilienbeschreibung mit Angaben zu Ausstattung, Besonderheiten, Zustand und Alleinstellungsmerkmalen
- **Bild-URLs**: Array mit Links zu Objektfotos, zentral für visuelle Analysen, Exposés und Präsentationen
- **Adresse**: Vollständige Standortangaben inkl. Straße, Stadtteil, Ort und Postleitzahl zur geografischen Auswertung
- **Preis**: Angegebener Kauf- oder Mietpreis in Euro, elementar für Marktanalysen, Wertermittlungen und Investitionsentscheidungen
- **Preis pro Einheit**: Quadratmeterpreis, ermöglicht Vergleichbarkeit verschiedener Immobilientypen und -größen
- **Rate (pro Monat)**: Monatliche Mietrate bei Mietobjekten, essenziell für Ertragsberechnung und Mietmarktanalysen
- **Details**: Strukturierte Objektspezifikationen wie Zimmeranzahl, Wohnfläche, Grundstücksgröße, Baujahr, Energieklassen und besondere Ausstattungen
- **Verkäufer**: Informationen zum Anbieter oder Makler, einschließlich Kontaktdaten und Anbieterart (privat, Makler, Projektentwickler)

## Nutzungshinweise und Best Practices

### Umsetzungsschritte

1. **Eingabeparameter konfigurieren**: Stellen Sie das JSON-Input mit den gewünschten Retry-Limits, Proxy-Einstellungen und Ziel-URLs gemäß Ihrer Recherchezwecke zusammen.
2. **Suchkriterien definieren**: Nutzen Sie die erweiterten Suchmöglichkeiten von Immowelt.de, um gezielte URLs nach Objektart, Standort und Preisspanne zu generieren.
3. **Extraktion durchführen**: Starten Sie den Scraper mit Ihren Parametern, behalten Sie den Fortschritt im Blick und passen Sie Einstellungen bei Bedarf an.
4. **Ergebnisse verarbeiten**: Importieren Sie die strukturierten Ausgabedaten in Ihr Analyse-Tool, Ihre Datenbank oder Ihre Visualisierungsplattform.

### Optimierungstipps

Passen Sie die Proxy-Einstellungen an Ihre Zielregion an, um optimalen Zugang zu gewährleisten und das Entdeckungsrisiko zu minimieren. Verwenden Sie möglichst Residential-Proxies für ein natürliches Surfverhalten. Setzen Sie angemessene Retry-Limits (typisch 2–3 Versuche pro URL), um Ausfallsicherheit und Effizienz auszubalancieren.

Limitieren Sie die Item-Anzahl pro URL entsprechend Ihrer Verarbeitungskapazität und Zielsetzung. Für tiefgehende Marktanalysen empfehlen sich 20–50 Items pro URL, für schnelle Übersichten sind 10–20 ausreichend. Beobachten Sie die Extraktionsgeschwindigkeit und passen Sie diese bei Bedarf an.

### Häufige Problembehebung

Begegnen Sie Rate-Limiting durch Verzögerungen zwischen Anfragen und den Einsatz hochwertiger Proxys. Gehen Sie unvollständiger Datenerfassung nach, indem Sie URL-Formate prüfen und sicherstellen, dass auf den Zielseiten erwartete Objekte angezeigt werden. Bewältigen Sie große Datenmengen durch Batch-Verarbeitung und Implementierung von Validierungsroutinen.

## Geschäftsanwendungen und Strategischer Nutzen

### Zeit- und Ressourceneffizienz

Dank Automatisierung können Marktforschung und Objektanalysen im Immobilienbereich umfassend und ohne mühsame Handarbeit durchgeführt werden. Aufgaben, die sonst Wochen manueller Recherche benötigen, werden in Stunden erledigt – so bleibt mehr Zeit für Analyse und Entscheidung.

### Praktische Anwendungen

Analyseprofis verfolgen Preisentwicklungen in verschiedenen Stadtteilen und Typen und identifizieren so Chancen und Marktverschiebungen. Investoren beurteilen potenzielle Akquisitionsziele anhand von Preisen, Erträgen und Objektmerkmalen über Märkte hinweg in Rekordzeit.

Projektentwickler führen Machbarkeitsstudien durch, analysieren vergleichbare Objekte und erkennen durch die Strukturdaten Unterschätzungen und Potenziale für neue Entwicklungen. Makler behalten Wettbewerber, Preisstrategien und Marktstellung stets im Blick.

### Strategischer Unternehmensnutzen

Die strukturierten Ausgabedaten ermöglichen Analysen des Quadratmeterpreises, Ertragsberechnung für Mietobjekte, Trendidentifikation oder räumliche Preisvergleiche. Diese Informationen stützen strategische Investments, Portfolio-Optimierung und Markteintrittsentscheidungen mit datenbasierter Sicherheit.

## Fazit

Der Immowelt.de Property Search Scraper verwandelt die manuelle Marktrecherche in einen automatisierten, effizienten Prozess und liefert umfassende Marktkenntnis. Die strukturierten Daten fördern gezielten Unternehmensausbau und fundierte Entscheidungen im Immobiliengeschäft – ein unverzichtbares Werkzeug für alle, die im deutschen Markt agieren.

Bereit, Ihre Immobilien-Datenbeschaffung zu optimieren? Starten Sie jetzt mit der Extraktion wertvoller Objektdaten von Deutschlands führender Plattform und sichern Sie sich einen Wettbewerbsvorteil durch umfassende, automatisierte Markteinblicke!

# Related Actors

- [**Immowelt.de Property Details Scraper**](https://apify.com/ecomscrape/immowelt-property-details-scraper): A specialized data extraction tool engineered to harvest detailed property information from Immowelt's dominant German real estate marketplace.

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about Immowelt.de Property Search Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.