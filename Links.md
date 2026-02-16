When links are returned in the data from the back end, they almost always point to the page in question via its resourceApi link rather than to its actual path.

<img width="477" height="65" alt="image" src="https://github.com/user-attachments/assets/bcb5d8a2-8158-4c27-a708-ad4ffc8c9f26" />

From the API's point of view this makes sense and means a user can navigate around the API responses to other documents, but it is a little problematic from the front end point of view. If a link just receives that as an href it will direct the user to access the actual API endpoint (and then likely abandon the website in fear and confusion).

To handle this we have a small composable called [formatLink](https://github.com/visitscotland/visitscotland-dot-com-frontend/blob/main/composables/formatLink.ts). That should be invoked pretty much [everywhere that a link is being rendered](https://github.com/visitscotland/visitscotland-dot-com-frontend/blob/main/components/Modules/VsBrCategoryGrid.vue#L19) to the user, or passed to a component in the component library, and it will ensure that the link points to the correct path, which will then access the API directly