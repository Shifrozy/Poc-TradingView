# Candle POC (Point of Control) Indicator

This is a **Pine Script v6** indicator for TradingView that draws a thin horizontal line at the **Point of Control (POC)** for each candle.  
The POC is calculated using the `(high + low + close) / 3` formula (HLC3 approximation), which works both on time-based and Renko charts.  

## ✨ Features
- Plots a horizontal line per candle at its POC.
- Customizable **line color, transparency, and thickness**.
- Works with **time-based candles** and **Renko candles**.
- Mimics the original POC behavior in TradingView.

## ⚙️ Inputs
- `POC Line Color` → Choose your line color.  
- `Line Transparency` → Set transparency (0 = solid, 100 = invisible).  
- `Line Thickness` → Set line width in pixels.  

## 📜 Code
The script is written in **Pine Script v6**. Save it with the extension:
