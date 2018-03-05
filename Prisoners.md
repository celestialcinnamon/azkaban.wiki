Ang `azkaban/src/Prisoners.js` ay naglalaman ng class na `Prisoner`. Naglalaman ito ng mga method para makapag-CRUD ng mga prisoner.

**CRUD** - Create, Read, Update, Delete

## "Create" Methods

1. **`addNewPrisoner({firstname, lastname, middlename, age})`**

   Isang method na magdaragdag ng bagong prisoner. 

   **PAANO:** Gamit ang [`fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) method, [mag-send ng `POST` data](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#Uploading_JSON_data) sa `https://localhost/jailmon/index.php/prisoners/add_prisoner`.

## "Read" Methods
1. **`getPrisoners()`**

   Isang method na kukuha ng lahat ng prisoner na nasa database.

   **PAANO:** Gamit ang [`fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch), [kunin ang JSON output](https://developer.mozilla.org/en-US/docs/Web/API/Body/json) ng `https://localhost/jailmonindex.php/get_prisoners`.