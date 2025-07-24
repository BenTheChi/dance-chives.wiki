## Dance Chives: It's a platform that hosts Breakdancing Events

**Problem:** Right now, the dance community is too disparate for conventional social media [Instagram] to be a viable solution for marketing + hosting events.
**Solution:** Dance Chives. It's a site where people in the dance community can upload information about breakdancing events. 
***


Dance Chives's stack is Next/TS/Tailwind/Neo4j. Ben and I have also recently begun integrating SQL for Authorization handling. The db is **PostgreSQL**. Right now, we seem to be encountering pain points around the two dbs. Neo4j is handling the logic for the queries (CRUD for events). 
--**add-event**: this page is the one we've been working on the most. 

**The SQL db is tied to GCP (Google Cloud Platform). **

Would suggest new collaborators familiarize themselves w/ Figma diagrams and Neo4j graph DB flow diagrams in the Discord. We meet at 9:00 PM EST (my time) on Wednesday, but is 6 in Ben's timezone (PST). 