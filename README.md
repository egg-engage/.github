## Overview
**Egg** is a social media analytics app tailored for micro content creators. It aggregates content performance across **YouTube, Instagram, and TikTok** and transforms raw metrics into **actionable content strategy recommendations** to help creators improve engagement and growth.

## 🚀 Key Features

### Unified Analytics Dashboard
Egg unifies performance metrics across three platforms into a single view. Users can select:
- **Last 1 week**
- **Last 1 month**

Available metrics:
- Engagement rate  
- Total views  
- Followers growth  

### Platform-Specific Analytics
Each connected platform has its own detailed analytics page, providing:
- Platform performance highlights
- Discovered performance patterns from historical content
- Analytics graphs:
  - Engagement rate
  - Total views
  - Total likes

### Actionable Content Strategy Recommendations
Egg analyzes content performance patterns to identify a **winning content formula** and generates clear content strategy recommendations to help improve:
- Views
- Likes
- Shares
- Comments

Insights are presented as concise, easy-to-understand recommendation cards.

## 🛠 Tech Stack

### Frontend
- **Language / Framework:** Swift + SwiftUI  
- **Architecture:** MVVM (Model–View–ViewModel)

### Backend
- **BaaS:** Firebase  
  - Authentication  
  - Firestore read/write  
  - Cloud-based data handling  
  - User token & API credential management  

### Database
- **Firebase Firestore**
  - Social media analytics & content metrics
  - User account information
  - OAuth tokens and platform models

### Machine Learning
- **CoreML**
  - Object detection model (COCO dataset)
  - Used to detect whether a person/face appears in content thumbnails

## 🔌 Third-Party Integrations

- **YouTube Data API & YouTube Analytics API**  
  Used to retrieve channel, video, and engagement metrics.

- **Instagram Graph API**  
  Used to retrieve profile insights and media performance data.

- **TikTok API**  
  Planned integration for retrieving content and account analytics.

## 📌 Project Status
🚧 **Active development**

## 🎯 Goal
Egg aims to make professional-grade social media analytics accessible for micro creators by turning complex data into clear, actionable insights.
