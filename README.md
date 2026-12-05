## My Collaborations & Group Projects
 
### Pumpkin Cultivar Identifier (Senior Capstone Project, Proprietary Source Code)
Built an AI-powered web application that identifies pumpkin cultivars from a photo, deployed for a real client and handed off to the next team.
 
- **Client:** Michael Bopp ([@wooki3furball](https://github.com/wooki3furball)) for Braeutigam Orchards in Belleville, IL
- **My Role:** Frontend Developer, Scrum Lead, Documentation & Testing Lead
- **Tech Stack:** JavaScript, Python, Flask, HTML/CSS, Bootstrap 5, Jest, Google Maps API, Firebase, GCP, TensorBoard, Roboflow
- **Collaborated On:** Docker, Dolt
 
#### Key Contributions
 
- **Testing & Documentation:** Wrote 281 of the team's 373 Jest tests, helping reach 99% line and 95% branch coverage across site scripts, including upload, HEIC conversion, map popups, ratings, and randomized coordinates. Documented the test suite's organization, coverage, execution procedures, and testing considerations to support future maintenance and development.
- **User testing:** Ran two rounds of user testing (14 and 13 respondents). Reported bugs fell from 50% to 16.7%, and "would use again" rose from 85.7% to 100%.
- **Frontend:** Designed the user interface and integrated the Google Maps API to plot identified pumpkins as map markers, with randomized coordinates to protect location privacy.
- **Cloud and deployment:** Provisioned the GCP environment and authored a from-scratch deployment guide covering the Dolt database VM, Docker, Cloud Run, Firebase Hosting, Cloudflare Turnstile, and Google OAuth.
- **Machine learning:** Labeled ~330 of the team's ~1,000 training images and set up the grid search and TensorBoard tracking for a YOLOv8s-cls classifier that reached 85.8% test accuracy (95.3% top-5).
- **Scrum and handoff:** Led the Scrum lifecycle by authoring project planning documentation, maintaining and prioritizing the development backlog, and re-prioritizing epics to prevent bottlenecks. Organized the GitHub handoff documentation, including the frontend functionality inventory, future enhancements, and a two-semester roadmap to support the incoming team's transition.

---

Here are the projects I have worked on hosted by other developers:

### [Vengeance](https://github.com/27Tsogjan/Final-Project) – Hosted by [@27Tsogjan](https://github.com/27Tsogjan)

- **Context:** CS382 final project, team project (in progress)
- **Tech Stack:** C#, Unity
- **Overview:** Dungeon crawler built in Unity
- **My Role:** Generalist Game Programmer
- **Key Contributions:**
  - Wrote the C# gameplay scripts, adapting a few tutorial scripts into the codebase
  - Designed and implemented the inventory system and shop UI.
  - Built the battle system, starting from a tutorial and adapting it to the rest of the game
  - Collaborated with a teammate who builds on and edits the scripts, debugging and fixing bugs together
 
### [Space SHMUP](https://github.com/27Tsogjan/Space-SHMUP) – Hosted by [@27Tsogjan](https://github.com/27Tsogjan)
 
- **Context:** CS382 Project 3, team project. Repo hosted by a teammate, who committed my scripts from a private repo
- **Tech Stack:** C#, Unity
- **Overview:** Vertical space shoot-'em-up built from the chapter 32 tutorial in *Introduction to Game Design, Prototyping, and Development*
- **My Additions:** Wrote the scoring system, game over screen, and Enemy_5
