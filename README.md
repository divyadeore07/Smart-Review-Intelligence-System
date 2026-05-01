# Smart-Review-Intelligence-System
Developed a Smart Review Intelligence System using Flask, TextBlob, and data analytics to perform sentiment analysis, categorize feedback, generate AI-driven recommendations, and visualize business insights through an interactive dashboard.
## 🎯 Key Features

### 🔍 Sentiment Analysis (Hybrid NLP Engine)
- Combines TextBlob polarity with user ratings
- Classifies feedback as Positive, Negative, or Neutral
- Handles edge cases like "rating-only" inputs

### 🧠 Intelligent Categorization
- Automatically classifies reviews into:
  - Service
  - Food
  - Ambiance
  - Price
- Uses keyword-based classification logic

### 📊 Admin Dashboard
- Displays total reviews and recent feedback
- Real-time alert system for consecutive negative reviews
- Clean and interactive UI for monitoring

### 🔄 Google Form Integration
- Syncs real-time data from Google Sheets (CSV)
- Automatically processes and stores new reviews
- Prevents duplicate entries

### 📈 NLP Analytics Dashboard
- Department-wise efficiency analysis
- Positive vs negative sentiment distribution
- Top positive and negative keywords (entity extraction)
- Neural health score calculation

### ⚠️ Predictive Risk Engine
- Detects operational risks in:
  - Service delays
  - Food quality
  - Ambiance
  - Pricing
- Calculates customer churn probability
- Tracks feedback trends over time

### 🤖 AI Recommendation Engine
- Generates actionable insights based on:
  - Sentiment trends
  - Risk levels
  - Customer churn
- Prioritizes issues (High, Medium, Low)

### 👨‍💼 Staff Performance Tracking
- Tracks individual staff performance
- Calculates:
  - Average rating
  - Positivity percentage
- Links feedback directly to staff members

### ☁️ Word Cloud Analysis
- Extracts most frequent meaningful words
- Removes stop words for better insights
- Visualizes key discussion topics

### 🔐 Authentication System
- Secure admin login
- Session-based access control

### 📤 Data Export
- Export reviews as CSV file
- Useful for reporting and analysis

## 🛠️ Technologies Used

- **Backend:** Flask (Python)
- **Database:** SQLite (SQLAlchemy ORM)
- **NLP:** TextBlob
- **Data Processing:** Pandas
- **Frontend:** HTML, CSS, JavaScript
- **API Handling:** Requests
- **Visualization:** Chart.js (via templates)
