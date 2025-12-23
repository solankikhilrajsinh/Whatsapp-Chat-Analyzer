## WhatsApp Chat Analysis System
The WhatsApp Chat Analysis System is a data analytics application developed using Python, FastAPI, and Streamlit. It allows users to upload exported WhatsApp chat files (without media) and generates detailed insights for both personal and group conversations. The system analyzes message patterns, user activity, media sharing, emojis, and timelines through interactive visualizations, providing a clear understanding of communication behavior.


## Features
- Supports analysis of both personal and group WhatsApp chats
- Displays overall statistics including total messages, total words, media shared, and links shared
- Monthly and daily timeline analysis of chat activity
- Activity heatmaps including most busy day, most busy month, and weekly activity map
- Identification of the most active users with name-based statistics and visual graphs
- Word cloud generation to visualize frequently used words
- Analysis of most common words excluding stopwords
- Emoji analysis with percentage-based pie charts and tabular representation
- Interactive graphs and bar charts for all analytical outputs


## Tech Stack
- Python 3.11.9 (stable version)
- FastAPI (Backend processing)
- Streamlit (Frontend visualization)
- Pandas (Data manipulation)
- Matplotlib and Seaborn (Data visualization)
- WordCloud
- URLExtract
- Emoji and text-processing libraries


## Dataset / Input
The system works with WhatsApp chat files exported without media. Users can upload:
- Individual chat exports
- Group chat exports (supports multiple participants)


## How It Works
1. Users export WhatsApp chats without media and upload the text file to the application.
2. The system cleans and preprocesses chat data, extracting messages, users, dates, emojis, and URLs.
3. Statistical metrics are computed for messages, words, media, and links.
4. Visual insights are generated using bar charts, timelines, heatmaps, pie charts, and word clouds.
5. Streamlit renders all analytics through an interactive and user-friendly dashboard.


## Conclusion
The WhatsApp Chat Analysis System provides a comprehensive and visually rich platform for understanding chat behavior and communication patterns. By combining FastAPI processing with Streamlit-based visualizations, the project delivers real-time insights in an intuitive manner. It demonstrates strong skills in data analysis, visualization, and full-stack Python development, making it suitable for both personal use and scalable analytical applications.


350 description repo
A WhatsApp Chat Analysis System built using Python, FastAPI, and Streamlit. It analyzes exported WhatsApp chats to generate insights such as message counts, timelines, activity maps, word clouds, emoji analysis, and user statistics through interactive graphs and visualizations.