# Inspiratory Capacity & PIC Score Predictor

A web-based clinical calculator for predicting Inspiratory Capacity (IC) based on the Polgar & Promadhat (1979) values and calculating the "PIC Score" (Pain, Inspiration, Cough).

## Features

-   **Modern Mobile-Friendly UI**: A responsive, card-based interface optimized for bedside use on phones and tablets.
-   **Real-Time Calculations**: Instant updates for Predicted IC, Goal Volume, and Alert Volume as you type.
-   **Automated Scoring**: The "Inspiration Score" is automatically derived from the patient's spirometry attempt relative to their calculated goals.
-   **Legacy Mode**: Includes access to the original desktop-oriented interface for reference.

## Files

-   `index.html`: The new, modern application.
-   `old_index.html`: The original legacy version.

## Usage

1.  Open `index.html` in any modern web browser.
2.  **Patient Demographics**: Enter sex, height, age, and weight to calculate the "Predicted Inspiratory Capacity".
3.  **Clinical Assessment**:
    *   **Pain**: Select patient reported pain level (1-3).
    *   **Cough**: Select cough strength (1-3).
    *   **Incentive Spirometry**: Enter the volume the patient actually achieved. The system will auto-calculate the "Inspiration Score" (1-4).
4.  **Results**: View the Total PIC Score at the bottom.

## switcher
You can toggle between the **Modern** and **Legacy** views using the link in the page header.
