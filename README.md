# Auckland Explorer

**Purpose:** help people discover Auckland destinations using their request, optional location, current weather, and verified nearby place-search results.
**Workflow:** browser chat → consented coordinates and guided preferences → FastAPI queries TomTom, OpenWeather, and Safeswim → Gemini selects from verified candidates (NVIDIA fallback) → validated cards and Leaflet map.

The existing static site remains on GitHub Pages. The existing Render API service is preserved; a separate Render staging service can serve both the API and frontend.

## What the chat does

- Keeps free-text prompts and adds category, radius (2/3/5 km), and travel-mode choices.
- Remembers category, radius, and travel choices in browser storage when enabled; it never saves chat prompts or adds stored choices to provider calls beyond the current request.
- Clearly labels “All categories” as three place searches. The backend limits AI context to the five closest verified candidates per selected category to keep prompts bounded.
- Shows the request's elapsed time and operational progress, not private model reasoning.
- Uses Auckland Central when location is not shared. Browser geolocation is requested only after the user explicitly chooses to share.
- Saves precise coordinates in the browser only after consent. The backend uses them for TomTom place search, OpenWeather, Safeswim, distance checks, and the Auckland Transport planner link. The result map requests OpenStreetMap tiles for its displayed area. Coordinates are not added to the Gemini/NVIDIA prompt or application logs.
- Sends candidate IDs, nearby place names/categories, the user's prompt/preferences, and available weather to the AI provider. Nearby names and weather can still imply an approximate area.
- Validates each AI-selected candidate ID and constructs its displayed coordinates and directions URL from the trusted TomTom record. The AI cannot introduce new destination coordinates or URLs.
- Calculates and labels straight-line distance separately from transport/road distance.
- Displays a separate swimming safety notice. Missing/unavailable Safeswim data is “unverified”, never an automatic safe/green result.
- Does not enable Google Maps grounding. As currently documented, Maps grounding has no free-tier availability and can incur usage charges. Directions are ordinary outbound links; no Google Maps API is called.

## Local development

Use Python 3.11+ and install the pinned/ranged backend dependencies:

```powershell
Set-Location backend
python -m pip install -r app/requirements.txt
python -m uvicorn app.main:app --reload
```

Run these commands from the `backend` directory. Open `http://127.0.0.1:8000/chat.html` (not a `file://` page) so the browser uses the local API. Each submitted chat request logs a received and completed line in the terminal, but intentionally does not log the prompt or coordinates. `/`, `/docs`, and `/health` are also available. A successful `/health` check does not verify provider credentials; use a real chat request to confirm the displayed provider.

## Tests and local visual checks

Backend tests mock external services and AI providers; they do not make live, billable calls. For manual visual verification, start the local server above, then check:

1. The chat layout, theme picker, keyboard focus, and responsive controls.
2. First-visit location prompt: no geolocation request until “Share my location” is pressed; the default option works without consent.
3. A mocked or credentialed recommendation: cards, details, AT link, Safeswim status, markers, and all three radius circles. Mock-based automated tests prove application behavior but do not prove provider availability.
4. Radius changes update visible cards and destination markers and clearly label straight-line distances.
5. Denied location, API failure, empty results, and map-load failure remain understandable and safe.
6. `/health`, `/`, `/chat.html`, and `/docs` load through the FastAPI server.

Live API verification requires your own provider credentials, sends location data to external services, and may incur provider charges. It is not part of the automated test suite.

## Current limitations

- The result map uses the public OpenStreetMap tile service with attribution. It is intended for modest use, not as a guaranteed unlimited production tile service; review its current usage policy and move to a suitable provider if traffic grows.
- The Safeswim endpoint returns site quality codes but no timestamp in the checked response. The app selects the nearest returned site, reports RED as a warning, and keeps GREEN/unknown data explicitly unverified; it never treats a GREEN response as a guarantee or verifies the user's destination.
- AI-created relevance rationales are suggestions, not official destination facts. Check linked destination/transport information before travelling.
- No account database, analytics, or persistent backend cache is introduced. The browser's opted-in location remains stored locally until the user chooses “Stop sharing and forget” or clears browser storage.


1. How I planned the project tasks

I began by defining Auckland Explorer's core purpose: to develop a location-based AI travel agent that combines user preferences with relevant Auckland information. I used GitHub Projects to divide the work into four sprints, organising tasks around backend functionality and frontend development. Each sprint provided a manageable set of tasks, while the post-sprint stage allowed me to address remaining bugs, refine the interface and deploy the outcome. As development progressed, some tasks were moved or combined because of dependencies, unexpected errors and the approaching deadline. This approach helped me prioritise core functionality before additional visual improvements.

2. The Explorer page and regional destinations

The Explorer page was designed to offer an alternative to interacting exclusively through chat. It presents destination information across beaches, parks and attractions, with concise descriptions, images and links to further information. Peer feedback, particularly the suggestion to organise destinations by Auckland region, influenced the final design. I incorporated regional coverage to help users discover places beyond a single central location. Each category also provides an option to ask the AI about a selected destination, connecting browsing with personalised recommendations.

3. The homepage and contact page

I designed the homepage to explain Auckland Explorer's purpose and help first-time visitors understand how to use it. Clear descriptions and the “Browse Auckland” and “Ask Auckland Explorer” options provide distinct starting points for users who want to explore destinations or request personalised recommendations. I also created a contact page so users can communicate what they found useful and what needs improvement. This provides a way to collect feedback for future refinements instead of relying exclusively on my own assumptions.

4. The AI Explorer page and user preferences

The chat interface follows familiar conversational design conventions so users can submit requests and understand the resulting recommendations. I included travel preferences and options alongside the chat to help users specify relevant requirements without having to explain everything through repeated prompts. I also changed quick prompts so they populate the input field instead of immediately submitting a fixed message. This allows users to edit the suggested wording and add their own details before sending a request. It improves user control and can reduce unnecessary repeat requests, although the actual API usage depends on how users interact with the system.

 5. Colour design, themes and readability

I initially chose a deep blue and purple palette to create the futuristic visual style I envisioned for Auckland Explorer. I later extended the design to include additional themes, such as lavender, ocean, sunset and forest, as well as light and dark modes. These options give users control over the appearance of the website. I also worked on maintaining readable text contrast across themes and applying styling consistently through a centralised stylesheet. The purpose was not merely to add decorative choices, but to preserve usability as the appearance changed.

6. Website structure and navigation

I replaced the original single-page design with separate pages for the homepage, Explorer, chat and contact sections. This made individual components easier to organise, modify and test without unnecessarily affecting other pages. I also consolidated shared styling into `styles.css`, reducing duplicated CSS and making visual changes easier to maintain. Peer feedback identified the need for a back-navigation option, so I refined the navigation to provide a predictable route to the structurally previous page. I positioned the chat link after the destination categories so users could browse places before moving to personalised recommendations.

Keeping the prototype focused on a small number of clearly defined pages also made it easier to manage the project within the available development time.

 7. Location selection, consent and privacy

Location is a central part of Auckland Explorer because distance and nearby recommendations depend on the user's chosen location. I centralised the relevant frontend location logic so the application could reuse the selected location across destination categories instead of duplicating location-handling code in each page. Users can grant browser geolocation permission or adjust the selected location manually on the map. A change-location option helps prevent outdated location information from producing misleading distances.

The location feature calculates approximate distances to destinations, but these are not substitutes for road routes or actual journey times. I also considered privacy when designing the backend data flow: precise coordinates are needed for retrieving nearby places and positioning map markers, but should not be included in AI prompts when the model can select from a verified list of candidates. Precise location data should not be unnecessarily stored or exposed in logs. These decisions reflect the need to balance personalised functionality with user control and data minimisation.

8. Maps, distance sorting and directions

The Explorer map allows users to view and adjust their selected location using Leaflet and OpenStreetMap. I added approximate destination distances to help users identify nearby options and introduced distance sorting so they can compare closer and farther destinations without manually searching through the entire list.

I removed the individual map display from each destination card because it repeated functionality available through the main Explorer map and external directions links. Instead, destination buttons open Google Maps using destination-specific links. This simplified the interface while retaining access to detailed directions. A remaining limitation is that approximate distance does not establish the fastest or most practical route; integrating verified transport routes and journey times would improve this feature.

9. Security and reliable destination information

I added `escapeHtml()` when displaying API-generated text so that untrusted content is encoded before being inserted into HTML. This reduces the risk of generated text being interpreted as markup or executable code. It is a precaution rather than a guarantee of complete security, so the handling of untrusted content must remain appropriate to its display context.

I also added destination information links from relevant official tourism sources so users can investigate details beyond the application's summaries. These links improve the usefulness of the Explorer page and provide another source of information when users need current details. AI-generated descriptions and recommendations still require validation because neither an external provider nor a generated response guarantees complete accuracy.

10. AI model selection and provider fallback

The AI integration required a balance between response quality, availability, usage limits and affordability. When my initial Gemini integration encountered a quota error, I investigated alternative providers, including an NVIDIA-hosted model. This led me to introduce a primary-provider and fallback-provider approach so the application could attempt an alternative when the primary service failed.

This is a fallback strategy rather than load balancing, because the secondary model is used after a failure instead of distributing requests across providers. Testing also demonstrated that the fallback could fail independently, so multiple configured models do not guarantee uninterrupted service. The application must handle unavailable providers clearly, and further testing is required to establish the reliability and cost-effectiveness of the chosen configuration.

11. AI-augmented programming

I used FreeCodeCamp to establish a foundation in Python and used my prior knowledge of HTML, CSS and JavaScript when developing the website. I then used AI tools such as ChatGPT and Gemini as learning aids to understand unfamiliar programming concepts, investigate errors and prototype more advanced features. I made the main decisions about the product's purpose, architecture, features and interface rather than treating generated code as automatically correct.

AI assistance accelerated some development tasks, but it also introduced errors when suggested code did not match my file paths, dependencies or existing application structure. I therefore needed to understand the proposed changes, adapt them to my project and test their behaviour. This experience showed me that AI assistance is most useful when combined with clear requirements, knowledge of the codebase and independent verification.

12. Testing, feedback and iterative refinement

I used testing and trialling throughout development to identify problems with API integration, request validation, Python imports, navigation, map rendering and deployment. For example, the Leaflet map initially failed to display correctly inside a popup; I adjusted the behaviour so the popup became visible before the map recalculated its dimensions. I also corrected frontend-to-backend request mismatches and investigated deployment paths when pages appeared without their intended styling.

Peer feedback influenced the regional organisation of destination pages and improvements to the clarity of chat options. These changes show how I used observations and testing to refine the outcome rather than relying solely on my original design. My bug report records both successful and unsuccessful tests, including AI-provider failures that remained unresolved in some environments. This helps distinguish demonstrated functionality from features that still need improvement.

13. Publishing and deployment

My initial attempt to publish the website through GitHub Pages resulted in a 404 error and missing frontend styling because the source files were organised under a separate frontend folder. Moving files temporarily did not solve the entire problem because other pages and assets depended on the existing structure. I then configured a GitHub Actions workflow through `deploy.yml` to publish the frontend from the correct location.

Because GitHub Pages provides static hosting and cannot independently run my FastAPI backend, I deployed the backend separately to Render and configured it through `render.yaml`. This separation allowed the frontend and backend to be hosted using different services suited to their roles. I tested the deployed health endpoint and website, but the chat must be evaluated separately because a successful health check does not prove that external AI providers are responding successfully.

14. Overall planning and refinement

Auckland Explorer evolved through the combination of my original vision, project planning, research, AI-assisted learning, peer feedback and repeated testing. I prioritised core backend functionality, then developed the chat interface and destination pages, before addressing remaining integration, deployment and usability issues. Feedback influenced regional destination coverage, navigation and chat controls, while technical testing led to changes in request handling, map rendering and deployment configuration.

The resulting prototype is more integrated and usable than the initial design, but it still has limitations, including AI-provider availability, approximate rather than route-based travel information and the need for further systematic testing. These limitations inform the next development priorities and demonstrate why refining a digital outcome requires evaluating actual results rather than assuming the original plan will work without change.
