<h1 align="center">SmoothLevelScroller Script</h1>

<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/scroller.png" alt="SmoothLevelScroller">
</p>

## Overview  
The **SmoothLevelScroller** script provides **smooth scrolling** for a UI `ScrollRect`, ensuring **centered level selection** in level maps or menus. It dynamically calculates **scroll positions** and smoothly animates transitions for an enhanced user experience.  

---

## Key Variables  

- **`scrollRect (ScrollRect)`** – The `ScrollRect` component controlling scrolling.  
- **`contentRect (RectTransform)`** – The `RectTransform` of the scrollable content.  
- **`animationDuration (float)`** – Speed of the smooth scrolling transition.  

---

## Public Methods  

### **CenterOnLevel(RectTransform levelTransform, RectTransform lastActiveLevel, bool isNewLevelUnlocked)**  
✔ Centers the scroll view smoothly on the selected **level element**.  
✔ Determines **starting and target positions** dynamically.  
✔ Calls `CenterCoroutine()` to animate the transition.  

---

## Private Methods  

### **CenterCoroutine(RectTransform levelTransform, float startY)**  
✔ Animates the scroll view using **linear interpolation (`Lerp`)**.  
✔ Adjusts positions based on **content height & viewport**.  
✔ Ensures precise centering to prevent drift.  

---

## Summary  

The **SmoothLevelScroller** script improves **UI navigation** by smoothly centering levels within the viewport. It provides **seamless scrolling animations**, enhancing usability in **level selection menus**.  

🚀 **Easily integrate this script for a smoother user experience!** 😃  
