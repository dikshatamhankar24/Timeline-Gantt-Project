# 🕒 Project Timeline (React + TypeScript + Tailwind)

This project is a **Project Timeline / Gantt Chart** web app that helps teams visualize their work — who’s doing what, and when.  
It’s fully interactive, responsive, and built with **React**, **TypeScript**, and **Tailwind CSS**.


## 🌟 Overview

The timeline allows you to manage multiple teams such as **Frontend**, **Backend**, and **Design**,  
each having their own tasks with start and end dates.  
You can update task progress, change colors, and even add or delete tasks directly from the UI.

I built this project as a way to practice real-world project management visualization using React.


## ⚙️ Tech Stack

- **Frontend:** React (with TypeScript)
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion
- **State Management:** useState, useEffect hooks
- **Persistence:** Local Storage (saves your timeline data)
- **Deployment:** Vercel / GitHub Pages



## 💡 Key Features

- Add, edit, and delete tasks dynamically  
- Progress slider for each task  
- Responsive layout for all screen sizes  
- Light & dark theme support  
- Smooth transitions and animations  
- Team-based task organization  
- Today marker line (shows current date)  


## 🧱 Folder Structure
src/
components/
Timeline/
TimelineView.tsx
TimelineGrid.tsx
TaskBar.tsx
TaskDetailSidebar.tsx
primitives/
Button.tsx
Modal.tsx
hooks/
useTimeline.ts
types/
timeline.types.ts
styles/
globals.css
animations.css
