<h1 align="center">Storage Script</h1>

<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/Level_Script.png" alt="Level Script">
</p>

### **Storage Script Documentation**  

#### **Overview**  
The **Storage** class provides a **simple and efficient way** to **save and load player data** using `PlayerPrefs`. It supports **integers, floats, booleans, strings, enums**, and includes utility methods for deleting or resetting stored data.  

---

## **Key Features**  

- **Save & Load** `int`, `float`, `bool`, `string`, and `enum` values.  
- **Persistent storage** using `PlayerPrefs.Save()`.  
- **Delete individual keys or clear all stored data**.  

---

## **Public Methods**  

### 🔹 **Saving Data**  
```csharp
Storage.SaveInt(string key, int value);  
Storage.SaveFloat(string key, float value);  
Storage.SaveBool(string key, bool value);  
Storage.SaveString(string key, string value);  
Storage.SaveEnum<T>(string key, T enumValue);  
```
Saves the specified value under the given key in `PlayerPrefs`.

---

### 🔹 **Loading Data**  
```csharp
int value = Storage.LoadInt(string key, int defaultValue = 0);  
float value = Storage.LoadFloat(string key, float defaultValue = 0f);  
bool value = Storage.LoadBool(string key, bool defaultValue = false);  
string value = Storage.LoadString(string key, string defaultValue = "");  
T enumValue = Storage.LoadEnum<T>(string key, T defaultValue);  
```
Retrieves stored data, returning the **default value** if the key is not found.

---

### 🔹 **Data Management**  
```csharp
Storage.DeleteKey(string key);  // Deletes a specific key.  
Storage.ClearAllData();         // Clears all saved data.  
```
Use `ClearAllData()` with caution – **this action is irreversible**.

---

## **Usage Example**  
```csharp
Storage.SaveInt("PlayerScore", 100);  
int score = Storage.LoadInt("PlayerScore");
```

---

### **Conclusion**  
The **Storage** class is a **lightweight and flexible solution** for managing player progress and settings. It simplifies data persistence and can be **easily integrated into any Unity project**. 🚀  
