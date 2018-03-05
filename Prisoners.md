Ang `azkaban/src/Prisoners.js` ay naglalaman ng class na `Prisoner`. Naglalaman ito ng mga method para makapag-CRUD ng mga prisoner.

**CRUD** - Create, Read, Update, Delete

## "Create" Methods

1. **`addNewPrisoner({firstname, lastname, middlename, birthdate})`**

   Isang method na magdaragdag ng bagong prisoner. 

   **PAANO:** Gamit ang [`fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) method, [mag-send ng `POST` data](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#Uploading_JSON_data) sa `https://localhost/jailmon/index.php/prisoners/add_prisoner`.

## "Read" Methods
1. **`getPrisoners()`**

   Isang method na kukuha ng lahat ng prisoner na nasa database.

   **PAANO:** Gamit ang [`fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch), [kunin ang JSON output](https://developer.mozilla.org/en-US/docs/Web/API/Body/json) ng `https://localhost/jailmonindex.php/prisoners/get_prisoners`.

## "Update" Methods
1. **`updatePrisonerName(prisonerID, { newFirstname, newMiddlename, newLastname })`**

   Isang method na mag-a-update sa pangalan ng preso.

   **PAANO:** Gamit ang [`fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch), [i-send ang bagong data](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#Uploading_JSON_data) sa `http://localhost/jailmon/index.php/prisoners/update_prisoner_name`.


1. **`updatePrisonerBirthdate(prisonerID, newBirthdate)`**

   Isang method na mag-a-update sa pangalan ng preso.

   **PAANO:** Gamit ang [`fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch), [i-send ang bagong data](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#Uploading_JSON_data) sa `http://localhost/jailmon/index.php/prisoners/update_prisoner_name`.

## "Delete" Methods

1. **`deletePrisoner(prisonerID)`**

   Isang method na magdi-delete ng prisoner.ng

   **PAANO:** Gamit ang [`fetch()`](https://developer.mozila.org/en-US/docs/Web/API/Fetch_API/Using_Fetch), [i-send ang bago]