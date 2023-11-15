* Line 1: Imports the Firestore database reference (db) from the "firebase.config" module. This reference is likely initialized using the configuration object and Firebase initialization code.
* Line 2: Imports React hooks (useState and useEffect) and Firestore functions from the Firebase Firestore module. These functions include collection, onSnapshot, doc, addDoc, and deleteDoc.
* Line 4: Uses the collection function to get a reference to a Firestore collection. Replace "your_collection_name" with the actual name of your Firestore collection.
* Line 5: Utilizes the onSnapshot function to set up a real-time snapshot listener for the specified Firestore collection. The callback function is called whenever there are changes in the collection.
* Line 6: Uses the doc function to get a reference to a specific document within the Firestore collection. Replace "your_document_id" with the actual ID of the document.
* Line 7: Uses the addDoc function to add a new document to the Firestore collection. newDoc is an object containing the data you want to store in the new document.
* Line 8: Uses the deleteDoc function to delete a document from the Firestore collection. docRef is a reference to the document you want to delete.
* Line 11:Defines a functional component named App.
* Line 12:Initializes state for the component using the useState hook.
   - recipes represents an array that will store recipe data.
   - setRecipes is a function used to update the recipes state.
* Line 13 - 18: Initializes state for a form using the useState hook.
   - form represents the form data with properties title, desc, ingredients, and steps.
   - setForm is a function used to update the form state.
* Line 19: Initializes state for the component using the useState hook.
   - popupActive represents a boolean value indicating whether a popup is active or not.
   - setPopupActive is a function used to update the popupActive state.
* Line 21: Creates a reference to a Firestore collection named "recipes."
   - db is assumed to be a reference to the Firestore database, and the collection function is used to get a reference to a specific collection within that database.
* Line 23 - 33:Updating State with Mapped Data.
   - Uses the setRecipes function to update the state variable recipes.
   - Maps over the documents in the snapshot and constructs an array of recipe objects.
   - Each recipe object includes the document ID (id), a default viewing property set to false, and spread properties for the rest of the document 
     data.
* Line 35 - 47: Declares a function named handleView that takes an id parameter.
   - Creates a shallow copy of the recipes array using the spread operator ([...recipes]).
   - Iterates over each recipe object in the cloned recipesClone array.
   - Checks if the current recipe's ID matches the provided id.
   - If true, toggles the viewing property (from true to false or vice versa).
   - If false, sets the viewing property to false.
   - Uses the setRecipes function to update the state variable recipes with the modified recipesClone array.
   - In summary, the handleView function is designed to toggle the viewing property for a specific recipe identified by its id. It ensures that 
     only the selected recipe has its viewing property toggled to true, while all other recipes have their viewing properties set to false. This 
     functionality is often used to control the visibility or "viewing" status of individual recipes in a list or grid.
* Line 49: Declares a function named handleSubmit that takes an event (e) as a parameter.
* Line 50: Prevents the default behavior of the form submission to 
         avoid a page refresh.
* Line 52 - 60: Form validation.
   - Checks if any of the required form fields (title, desc, 
      ingredients, steps) are empty.
   - Displays an alert if any field is empty and stops further 
     execution of the function using return.
* Line 62: Uses the addDoc function to add a new document to the 
           Firestore collection (recipesCollectionRef) with the data 
           from the form (form).
* Line 64 - 70: Uses the setForm function to reset the form state to 
                its initial values, clearing the input fields.
* Line 71: Uses the setPopupActive function to set the popupActive 
           state to false, closing the popup or form.
* Line 74: Declares a function named handleIngredient that takes an 
           event (e) and an index (i) as parameters.
* Line 75: Creates a shallow copy of the ingredients array in the 
           form using the spread operator ([...form.ingredients]).
* Line 77: Modifies the value at the specified index (i) in the cloned ingredientsClone array with the value from the event target.
* Line 79: Updating Form State with Cloned Ingredients Array.
    - Uses the setForm function to update the form state.
    - The spread operator (...form) is used to include the existing 
      properties of the form state, and ingredientsClone replaces 
      the ingredients property.
* Line 85: Declares a function named handleStep that takes an event 
           (e) and an index (i) as parameters.
* Line 86: Creates a shallow copy of the steps array in the form using the spread operator ([...form.steps]).
* Line 88: Modifies the value at the specified index (i) in the cloned stepsClone array with the value from the event target.
* Line 90: Updating Form State with Cloned Steps Array.
   - Uses the setForm function to update the form state.
   - The spread operator (...form) is used to include the existing 
     properties of the form state, and stepsClone replaces the 
     steps property.
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
```javascript
1 import { db } from "./firebase.config"
2 import { useState, useEffect } from "react"
3 import {
4  collection,
5  onSnapshot,
6  doc,
7  addDoc,
8  deleteDoc
9 } from "firebase/firestore"
10
11 function App() {
12  const [recipes, setRecipes] = useState([])
13  const [form, setForm] = useState({
14    title: "",
15    desc: "",
16    ingredients: [],
17    steps: []
18  })
19  const [popupActive, setPopupActive] = useState(false)
20
21  const recipesCollectionRef = collection(db, "recipes")
22
23  useEffect(() => {
24    onSnapshot(recipesCollectionRef, snapshot => {
25      setRecipes(snapshot.docs.map(doc => {
26        return {
27          id: doc.id,
28          viewing: false,
29          ...doc.data()
30        }
31      }))
32    })
33  }, [])
34
35  const handleView = id => {
36    const recipesClone = [...recipes]
37
38    recipesClone.forEach(recipe => {
39      if (recipe.id === id) {
40        recipe.viewing = !recipe.viewing
41      } else {
42        recipe.viewing = false
43      }
44    })
45
46    setRecipes(recipesClone)
47  }
48
49  const handleSubmit = e => {
50    e.preventDefault()
51
52    if (
53      !form.title ||
54      !form.desc ||
55      !form.ingredients ||
56      !form.steps
57    ) {
58      alert("Please fill out all fields")
59      return
60    }
61
62 
63   addDoc(recipesCollectionRef, form)
64
65    setForm({
66      title: "",
67      desc: "",
68      ingredients: [],
69      steps: []
70    })
71
72    setPopupActive(false)
73  }
74
75  const handleIngredient = (e, i) => {
76    const ingredientsClone = [...form.ingredients]
77
78    ingredientsClone[i] = e.target.value
79
80    setForm({
81      ...form,
82      ingredients: ingredientsClone
83    })
84  }
85
86  const handleStep = (e, i) => {
87    const stepsClone = [...form.steps]
88
89    stepsClone[i] = e.target.value
90
91    setForm({
92      ...form,
93      steps: stepsClone
94    })
95  }
96
97  const handleIngredientCount = () => {
98    setForm({
99      ...form,
100      ingredients: [...form.ingredients, ""]
101    })
102  }
103
104 const handleStepCount = () => {
105    setForm({
106      ...form,
107      steps: [...form.steps, ""]
108    })
109  }
110
111  const removeRecipe = id => {
112    deleteDoc(doc(db, "recipes", id))
113  }
114
115  return (
116    <div className="App">
117      <h1>My recipes</h1>
118
119      <button onClick={() => setPopupActive(!popupActive)}>Add recipe</button>
120
121      <div className="recipes">
122       { recipes.map((recipe, i) => (
123          <div className="recipe" key={recipe.id}>
124            <h3>{ recipe.title }</h3>
125
126            <p dangerouslySetInnerHTML={{ __html: recipe.desc }}></p>
127
128            { recipe.viewing && <div>
129              <h4>Ingredients</h4>
130              <ul>
131                { recipe.ingredients.map((ingredient, i) => (
132                  <li key={i}>{ ingredient }</li>
133                ))}
134              </ul>
135
136              <h4>Steps</h4>
137              <ol>
138                { recipe.steps.map((step, i) => (
139                  <li key={i}>{ step }</li>
140                ))}
141              </ol>
142            </div>}
143
144            <div className="buttons">
145              <button onClick={() => handleView(recipe.id)}>View { recipe.viewing ? 'less' : 'more' }</button>
146              <button className="remove" onClick={() => removeRecipe(recipe.id)}>Remove</button>
147            </div>
148          </div>
149        ))}
150      </div>
151
152      { popupActive && <div className="popup">
153        <div className="popup-inner">
154          <h2>Add a new recipe</h2>
155
156          <form onSubmit={handleSubmit}>
157
158            <div className="form-group">
159              <label>Title</label>
160              <input 
161                type="text" 
162                value={form.title} 
163                onChange={e => setForm({...form, title: e.target.value})} />
164            </div>
165
166            <div className="form-group">
167              <label>Description</label>
168              <textarea 
169                type="text" 
170                value={form.desc} 
171                onChange={e => setForm({...form, desc: e.target.value})} />
172            </div>
173
174            <div className="form-group">
175              <label>Ingredients</label>
176              {
177                form.ingredients.map((ingredient, i) => (
178                  <input 
179                    type="text"
180                    key={i}
181                    value={ingredient} 
182
183                    onChange={e => handleIngredient(e, i)} />
184                ))
185              }
186              <button type="button" onClick={handleIngredientCount}>Add ingredient</button>
187            </div>
188
189            <div className="form-group">
190              <label>Steps</label>
191              {
192                form.steps.map((step, i) => (
193                  <textarea 
194                    type="text"
195                    key={i}
196                    value={step} 
197                    onChange={e => handleStep(e, i)} />
198                ))
199              }
200              <button type="button" onClick={handleStepCount}>Add step</button>
201            </div>
202
203            <div className="buttons">
204              <button type="submit">Submit</button>
205              <button type="button" className="remove" onClick={() => setPopupActive(false)}>Close</button>
206            </div>
207          </form>
208        </div>
209      </div>}
210    </div>
211  );
212 }
213
214 export default App;
```