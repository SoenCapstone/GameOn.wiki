## Usability Testing – Release 3

This study builds upon the previous usability testing conducted using Microsoft Clarity. In this iteration, a data-driven approach using PostHog analytics was used to capture real user behavior.

---

### a. Study Overview & Methodology

The purpose of this usability study is to evaluate the effectiveness of GameOn’s core user flow using real user interaction data collected through PostHog.

Unlike the previous iteration, this study follows an **unmoderated, free exploration approach**, where users were not given predefined tasks and instead interacted with the app naturally.

Participants:
- 15 users aged 18–35  
- Familiar with mobile applications and team-based activities  

Testing Environment:
- iOS mobile application (Expo development build)  
- Unmoderated usability testing  
- Data collected via PostHog (events, funnels, dashboards)

---

### b. Results Summary

- 100% sign-in rate (15/15 users)  
- 93% created a team (14/15 users)  
- 87% scheduled a match (13/15 users)  
- 69% submitted a score (9/13 users)  

#### Additional Observations
- A majority of participants selected **soccer** when creating a team  
- This suggests the sport selection flow is intuitive and easy to use  
- However, this introduces a **testing bias**, as other sports were less represented  

#### Key Insights
- Strong onboarding and team creation flow  
- High engagement with core features  
- **Main drop-off occurs at score submission (31%)**  
- Users who completed tasks did so quickly (low friction)  
- ~47% of users engaged with Playmaker organically  

---

### c. Identified Usability Issues

- Score submission is not easily discoverable  
- Users drop off after scheduling matches  
- Limited visibility of next-step actions  
- Overrepresentation of soccer limits broader testing coverage  

---

### d. Next Steps / Improvements

- Improve visibility of score submission after match scheduling  
- Add UI prompts to guide users through completing the match flow  
- Improve feature discoverability across the app  
- Encourage interaction with multiple sports to validate universal design  

---

### e. Key Difference from Previous Testing

Previous testing used **moderated, task-based usability testing** with Microsoft Clarity.

Release 3 uses **unmoderated, analytics-driven testing** with PostHog, capturing real user behavior instead of guided interactions.

---

### Conclusion

The GameOn core flow is intuitive and effective, with strong onboarding and engagement. However, improving score submission visibility represents the most important next step for enhancing the overall user experience.