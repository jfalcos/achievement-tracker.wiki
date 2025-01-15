
# Achievements Provider

## 1. Overview
- **Purpose:** This page explores potential game achievement providers, their features and how easy is it to integrate given a customers consent.  
- **Scope:** The scope of the research is all game platforms that track achievements and allow reading those achievements through web APIs.

---

## 2. Key Requirements
- _API Integration, user consent, web interface_  

---

## 3. Providers
### 3.1 Steam
- **Website/Docs:** [Link](https://developer.valvesoftware.com/wiki/Steam_Web_API#GetPlayerAchievements_(v0001))  
- **Features:** _Web interface to read user achievements, workflow to get a users consent._  
- **Pricing:** _Free_  
- **Pros:** _Major PC gaming platform, has a web api, workflow to get a users consent to access the data._  
- **Cons:** _N/A_
[Steam Research]()

### 3.2 GOG
- **Website/Docs:** [Link](https://gogapidocs.readthedocs.io/en/latest/index.html)  
- **Features:** _Web API to read user achievements by product_
- **Pricing:** _Free_  
- **Pros:** _Web API that targets user and product_  
- **Cons:** _Seems to be an unofficial API. Can be deprecated at any time._  

### 3.3 Epic
- **Website/Docs:** [Link](https://dev.epicgames.com/docs/epic-online-services)  
- **Features:** _Epic's online services API but does not seem to have an achievements interface to read a users achievements from any product_
- **Pricing:** _Free_  
- **Pros:** _N/A_  
- **Cons:** _No easy way to read a users achievements. Would need to scrape and wouldn't be user friendly._

### 3.4 Xbox
- **Website/Docs:** [Link](https://learn.microsoft.com/en-us/gaming/gdk/_content/gc/live/get-started/live-getstarted-nav)  
- **Features:** _Very comprehensive set of APIs. They have a lot of social features and a bunch of other stuff. The important thing is that they have rest/web APIs to read achievements_
- **Pricing:** _Free_  
- **Pros:** _Ton of features. Provides SDK and rest APIs_  
- **Cons:** _More setup than other partners. Requires setting up an app in "Partner Center"._

...There are more that I will be adding as I encounter them but for now these are a good start

---

## 4. Comparison Table

| Provider | Top Features                                                | Pricing | Pros                                                                 | Cons                                                 |
|----------|-------------------------------------------------------------|---------|-----------------------------------------------------------------------|------------------------------------------------------|
| **Steam** | Web API to read user achievements, user consent workflow   | Free    | Major PC gaming platform, well-documented API, user consent built-in  | N/A                                                  |
| **GOG**   | Web API to read achievements by product (unofficial)       | Free    | Straightforward API for user/product achievements                     | Unofficial; risk of deprecation                      |
| **Epic**  | Epic Online Services (limited/no official achievement API) | Free    | Large user base, robust dev portal                                    | No direct achievements reading endpoint, scraping required |
| **Xbox**  | Comprehensive REST and SDK APIs, social/achievement features | Free    | Feature-rich, official partner integration, strong developer support  | Requires setting up an app in Partner Center, more involved setup |

---

## 5. Recommendations
- **Shortlisted Providers:**  
  - **Steam** – Strong existing infrastructure for achievement tracking, straightforward user consent flow.  
  - **Xbox** – Robust official API with extensive documentation and support.

**Justification:**  
- Both **Steam** and **Xbox** provide well-documented APIs, official support, and clear consent flows for accessing user data. This makes integration more reliable and future-proof. GOG’s unofficial approach could be risky long-term, and Epic currently doesn’t offer an official solution for reading achievements.

---

## 6. Next Steps
- **Action Items:**
  1. Create developer accounts and app credentials for Steam and Xbox.
  2. Test authentication flows to confirm user consent processes.
  3. Conduct a small proof-of-concept integration with both providers.
  4. Evaluate data returned (achievement structures, response times, error handling).

- **Timeline:**
  - *Week 1:* Finalize providers and create dev accounts.  
  - *Week 2:* Implement proof-of-concept for Steam and Xbox.  
  - *Week 3:* Review results, finalize which provider(s) to integrate fully.

---

## 7. References
- **Steam Web API Docs:** [developer.valvesoftware.com/wiki/Steam_Web_API](https://developer.valvesoftware.com/wiki/Steam_Web_API#GetPlayerAchievements_(v0001))  
- **GOG API Docs (Unofficial):** [gogapidocs.readthedocs.io](https://gogapidocs.readthedocs.io/en/latest/index.html)  
- **Epic Online Services:** [dev.epicgames.com/docs/epic-online-services](https://dev.epicgames.com/docs/epic-online-services)  
- **Xbox Developer Docs:** [learn.microsoft.com/en-us/gaming/gdk](https://learn.microsoft.com/en-us/gaming/gdk/_content/gc/live/get-started/live-getstarted-nav)



