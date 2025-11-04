# Unconventional Data Sources for Economic Research

## 🚢 Shipping & Logistics Intelligence

### Vessel Tracking
- **MarineTraffic.com** - Real-time cargo vessel positions, port calls, idle time
  - Scrape patterns: Port congestion, trade route changes, commodity flows
  - Economic signal: Leading indicator for trade volumes, supply chain stress

### Flight Cargo Patterns
- **FlightAware/FlightRadar24** - Cargo flight frequencies
  - Pattern: Late-night cargo flights to measure e-commerce activity
  - Boeing 747F/777F tracking for high-value goods movement

## 🏗️ Construction & Real Estate Signals

### Satellite Parking Lot Analysis
- **Planet Labs imagery** - Retail parking lot occupancy
  - Measure foot traffic at big-box stores
  - Leading indicator for retail earnings

### Construction Permits
- Municipal building permit databases
  - New construction starts (forward-looking)
  - Renovation permits (homeowner confidence)

### Airbnb Activity
- **Inside Airbnb** - Listing density and pricing
  - Tourism health, gentrification patterns
  - Shadow rental market size

## 💼 Labor Market Alternatives

### Job Posting Velocity
- **Indeed/LinkedIn** - Rate of job posting/removal
  - Faster signal than BLS data
  - Skills demand trends

### H1B Visa Database
- **US Citizenship and Immigration Services** - Tech hiring proxy
  - Which companies are hiring specialized talent
  - Geographic distribution of tech jobs

### Craigslist Gigs Section
- Gig economy health indicator
  - Desperation index (multiple small gigs)
  - Geographic variations in informal economy

## 📱 Digital Activity Proxies

### App Store Rankings
- **App Annie/Sensor Tower** - Daily app rankings
  - Consumer spending on subscriptions
  - Gaming/entertainment spending

### Wikipedia Pageview Statistics
- **Wikimedia API** - Page views for companies, products, events
  - Interest spikes predict stock moves
  - Product launch success

### GitHub Activity
- **GitHub API** - Commit patterns, new repos, hiring
  - Weekend commits (startup hustle index)
  - Open source project health (tech ecosystem)

## 🍔 Consumer Activity in Real-Time

### Restaurant Reservations
- **OpenTable API** - Reservation volume by city/neighborhood
  - Discretionary spending indicator
  - Local economic health

### Food Delivery Patterns
- Scraping delivery time estimates (demand proxy)
- Menu price changes (inflation signals)

### Google Maps "Popular Times"
- Foot traffic patterns for businesses
- Recovery patterns post-disruption

## 🎲 Prediction & Sentiment Markets

### Polymarket/PredictIt
- Real-money prediction markets
  - Policy outcome probabilities
  - Economic event timing
  - Better than polls for some events

### Sports Betting Lines
- Odds movements as sentiment indicators
  - Consumer confidence (betting activity)
  - Geographic wealth patterns

### Options Market Microstructure
- Put/call ratios by sector
  - Implied correlation matrices
  - Tail risk pricing

## 🌍 Environmental Economic Indicators

### NOAA Weather Data
- Degree-days for energy demand
  - Agricultural growing conditions
  - Natural disaster impact zones

### Air Quality Indices
- **PurpleAir sensors** - Manufacturing activity proxy
  - Industrial production signals
  - Enforcement compliance patterns

### Nighttime Light Satellite Data
- **VIIRS Day/Night Band** - Economic activity from space
  - Blackouts, development patterns
  - Informal economy (not in official stats)

## 🏛️ Government & Public Records

### FOIA Request Databases
- What people/companies are asking about
  - Investigative interest (precursor to news)
  - Regulatory focus areas

### Lobbying Disclosure
- **OpenSecrets.org** - Who's lobbying for what
  - Industry priorities and concerns
  - Upcoming regulatory battles

### Government Procurement
- **USASpending.gov** - Contract awards
  - Defense spending patterns
  - Infrastructure investment signals

### Municipal Bond Offerings
- **EMMA database** - Local government financing needs
  - Fiscal stress indicators
  - Infrastructure investment

## 🎮 Gaming & Virtual Economies

### Steam Marketplace
- In-game item pricing (youth discretionary spending)
  - Gaming economy inflation
  - Player engagement (substitute for entertainment)

### NFT/Crypto Gaming
- Transaction volumes in play-to-earn games
  - Emerging market labor patterns
  - Digital goods as store of value

## 📡 Domain & Internet Infrastructure

### Domain Registrations
- **WHOIS databases** - New business formation
  - Geographic patterns
  - Industry clustering (crypto, AI, etc.)

### SSL Certificate Issuance
- **Certificate Transparency logs** - New web services
  - Tech company launch velocity
  - Infrastructure build-out

### GitHub Repository Creation
- New projects by topic
  - Technology adoption curves
  - Developer mindshare

## 🚗 Transportation & Mobility

### Ride-share Wait Times
- Uber/Lyft pickup time as demand indicator
  - Nightlife recovery
  - Business district activity

### Public Transit Ridership
- **Transit agency APIs** - Commuting patterns
  - Return to office trends
  - Tourism recovery

### Traffic Patterns
- **TomTom/INRIX** - Congestion indices
  - Economic activity proxy
  - Supply chain bottlenecks

## 🏪 Retail & E-commerce Signals

### Amazon Product Rankings
- Best seller rank velocity
  - Consumer demand shifts
  - Seasonal pattern changes

### Out-of-Stock Indicators
- Scraping inventory status
  - Supply chain constraints
  - Demand surges

### Pricing Bots
- Track dynamic pricing algorithms
  - Competitive intensity
  - Margin pressure indicators

## 🗣️ Social Media & Forums

### Reddit WallStreetBets
- Sentiment, position sizes, stock mentions
  - Retail investor activity
  - Meme stock identification

### LinkedIn Job Changes
- Profile updates, company growth
  - Talent migration patterns
  - Company momentum

### Twitter Financial Accounts
- Hedge fund manager sentiment
  - News velocity
  - Crisis detection

## 📊 Scraping Strategy Considerations

### Legal & Ethical
1. Check robots.txt and ToS
2. Respect rate limits
3. Use public APIs where available
4. Don't scrape personal data

### Technical Architecture
1. Rotating proxies for distributed scraping
2. Headless browsers for JavaScript-heavy sites
3. Data normalization pipelines
4. Time-series databases for storage

### Signal Quality
1. Validate against known data
2. Look for regime changes
3. Combine multiple alternative sources
4. Backtesting frameworks

## 🚀 Next Steps

1. Pick 2-3 sources that interest you
2. Build proof-of-concept scrapers
3. Test for signal quality
4. Build automated collection pipelines
5. Create anomaly detection systems

---

*Note: Many of these sources require careful consideration of legal, ethical, and technical constraints. Always verify compliance before scraping.*
