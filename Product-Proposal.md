# 📚 UniTasker Product Proposal

## 1. User Story & Acceptance Criteria

**User Story:**  
As a student, I want to create main tasks (like "Graduate") and subtasks (like "Buy cap and gown") so that I can stay organized and never miss important deadlines.

**Minimum Acceptance Criteria:**  
- Users can create and delete main tasks  
- Users can add and delete subtasks dynamically  
- Tasks and subtasks persist across sessions  
- Responsive UI on desktop and mobile  
- Secure user authentication implemented

---

## 2. Product Overview

**Product Name:** UniTasker  
**Team Name & Mascot:** UniTasker 🎓

UniTasker is a task management application designed specifically for college students. It helps students organize their academic and personal workloads by breaking down large goals into manageable tasks and subtasks.

---

## 3. Problem Statement

College students often juggle multiple responsibilities, deadlines, and projects. Without a clear system to organize and track these tasks, students can feel overwhelmed, leading to missed deadlines and increased stress.

---

## 4. Target Audience

- College students enrolled in various academic programs
- Students balancing coursework, extracurricular activities, and personal responsibilities
- Students seeking to improve organization, time management, and reduce task overwhelm

---

## 5. Goals & Objectives

- Provide an intuitive interface to create, view, and manage tasks and subtasks
- Enable task persistence across sessions through backend storage
- Offer responsive design for both desktop and mobile access
- Implement secure user authentication to protect personal task data
- Track progress metrics to motivate students and improve productivity
- Reduce repetitive task creation through task templates

---

## 6. Key Features

| Feature                  | Description                                          | Status          |
|--------------------------|------------------------------------------------------|-----------------|
| Create/Delete Tasks      | Add and remove main tasks                             | Implemented ✅  |
| Add/Delete Subtasks      | Manage subtasks dynamically under each task          | Implemented ✅  |
| Task Persistence        | Save tasks in database/localStorage                   | Implemented ✅  |
| Responsive UI            | Works seamlessly on mobile and desktop                | In progress 🚧  |
| User Authentication      | Secure login/logout with JWT                           | Planned         |
| Progress Tracking        | Show % of tasks completed before deadlines            | Planned         |
| Task Templates           | Reuse common task structures                           | Planned         |

---


## 7. Value Proposition & Knowledge Management Impact

UniTasker transforms mental clutter into actionable steps, reducing student stress and increasing academic success. By breaking down large goals into subtasks and tracking progress, UniTasker helps students focus on what matters most. It prevents repetitive creation of similar tasks by offering templates, saving time and increasing productivity.

**Primary Metric:**  
% of tasks completed before their deadlines (target > 80%)

---

## 8. Technical Overview

- **Frontend:** React with responsive design principles  
- **Backend:** Node.js with Express.js  
- **Database:** MongoDB (shared or internal)  
- **Authentication:** JWT-based token authentication  
- **Deployment:** Render (staging), Google Cloud (production)  
- **API:** RESTful endpoints documented via OpenAPI YAML  

---

## 9. Links & References

- [Product Proposal Document](./product-proposal.md)  
- [OpenAPI Specification](../api/openapi.yaml)  
- [Frontend Deployment URL](#) *(coming soon)*  
- [Backend Deployment URL](#) *(coming soon)*  
- [Wiki Home](../wiki)  
- [GitHub Project Board](../projects)  

---

## 10. Future Considerations & Extensions

- Integration with calendar apps (Google Calendar, Outlook)  
- Notifications and reminders via email or SMS  
- Mobile app with location-based features  
- AI-powered task prioritization suggestions  
- Enhanced accessibility features beyond baseline compliance  

---

*Prepared by UniTasker Team 🎓*

