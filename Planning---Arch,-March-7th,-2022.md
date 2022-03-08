## 🗓️ Date
## ⏰ Duration
1 hour
## 😀 Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Gabriel Granata |     ✔      |
| Mustafa Ali |     ✔      |


## 🎯 Goals
- Discuss Revisions of views and resume components
- Approval flow

## 📓 Discussion Topics
- Possible endpoints
- Changing entities to add revisions
- Adding Revision or Change Entntiy
- Additional properties


## 💭 Decisions
 - Add inRevision to a view to control if locked or not
 - add Change entity w/ old and new and type of change
 - Revision entity will have array of changes view, changed educations, changed skills, changed certs, changed experiences
 - Additional property pendingDeletion on every resume component 


## 🎥 Action Items
- Gabriel to work on Revision API