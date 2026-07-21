# future-and-option-calculator
Overview
The html file is a single-page, responsive web application for a Futures & Options (F&O) Quick Calculator. 
It is built using standard HTML, CSS, and vanilla JavaScript, operating entirely on the client side without needing a backend server. 
It features a dark-themed, dashboard-style user interface tailored for Indian stock market traders, denoted by the use of the Indian Rupee (₹) symbol.  

Key Features and Functionality:

Entry & Capital Calculation: Users can input a per-unit entry price, and the app instantly calculates the total capital required based on the selected lot size.  

Dynamic Lot Sizing: The calculator includes quick-select "chips" for common base lot sizes (20 and 65) and generates multiples of those bases (e.g., 20, 40, 60) for faster input. It also                           supports a custom lot size input via a toggle.  

Target Position & P&L Simulator: A dedicated panel allows users to input a target price to immediately calculate the resulting percentage move, total position value, and projected Profit                                   & Loss (P&L). This panel features bi-directional syncing, allowing a user to type in a target percentage (e.g., "+5%") and have the app automatically                                       calculate the exact target price.  

Quick Percentage Matrix: The right side of the interface displays a real-time table of predefined percentage moves (1%, 3%, 5%, 7%, 10%, 13%, 15%, and 17%). For each percentage, it shows                   the corresponding total value and P&L for both upward (▲) and downward (▼) price movements.  

Interactive Row Selection: Users can click directly on the cells within the percentage matrix to automatically set those values as their Target or Stop-Loss. When a row is selected, the app calculates and displays the Risk-to-Reward (R:R) ratio based on the opposing price point.  


Technical Details:

Styling: The design uses CSS variables for easy theme management, relying on a dark color palette with distinct green (#1FCB8E) for positive/up moves and red (#FF5C5C) for negative/down             moves. It utilizes CSS Grid and Flexbox to create a layout that gracefully collapses into a single-column view on mobile devices (screens under 720px).  
Typography: It imports and uses Google Fonts, specifically 'Manrope' for standard text and 'IBM Plex Mono' for numbers and financial data to ensure neat alignment.  
