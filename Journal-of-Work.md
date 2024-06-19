
#### Backend Development

**1. Initial Setup:**
- We started by creating a new Nest.js project to serve as the backend for our application.
- Necessary dependencies were installed, including `dicom-parser` for parsing DICOM files and `zod` for validation.

**2. Service Creation:**
- A `DicomService` was created to handle the reading and parsing of DICOM files. This service utilized `dicom-parser` to extract relevant information from the uploaded DICOM files.

**3. Controller Setup:**
- A `DicomController` was set up to handle file uploads via a POST request. This controller used `Multer` for handling file uploads and storing them in a designated directory.

**4. Enabling CORS:**
- To allow the frontend application to communicate with the backend, CORS (Cross-Origin Resource Sharing) was enabled in the Nest.js application.

**5. Serving Files:**
- The `DicomController` was updated to serve the uploaded DICOM files to the frontend via a GET request.

#### Frontend Development

**1. Initial Setup:**
- A new React.js project was created using Create React App with TypeScript.
- Dependencies such as `@mui/material` for Material UI components, `redux` and `@reduxjs/toolkit` for state management, and `cornerstone-core` and `cornerstone-tools` for DICOM viewing were installed.

**2. State Management:**
- Redux was set up to manage the application's state, including the uploaded file and its URL.
- A `dicomSlice` was created to handle actions related to setting and clearing the uploaded file and its URL.

**3. File Upload Component:**
- A `FileUpload` component was created using React Hook Form for handling file inputs and validation.
- This component dispatched actions to Redux to update the state with the uploaded file's information.

**4. DICOM Viewer Component:**
- A `DicomViewer` component was set up using `cornerstone-core` and `cornerstone-tools` to display the uploaded DICOM file.
- The component fetched the file URL from the Redux store and rendered the DICOM image.

**5. UI Enhancement:**
- The application’s UI was enhanced to improve user experience.
- The title "Rai's DICOM Reader" was centered at the top.
- Components were spaced well and centered, with the upload form and DICOM viewer neatly arranged using Material-UI components.

### Bug Fixes and Issues Resolved

**1. TypeScript Type Errors:**
- Issues related to type mismatches were resolved by ensuring that the correct types were used for DICOM file parsing.
- Adjustments were made to correctly handle `ArrayBuffer` and `Uint8Array` types.

**2. CORS Policy Issues:**
- The frontend was initially unable to communicate with the backend due to CORS policy restrictions.
- This was resolved by enabling CORS in the Nest.js application, allowing requests from the frontend's origin.

**3. File URL Handling:**
- The file URL was not correctly passed to the DICOM Viewer component.
- Logging and debugging steps were added to ensure that the file URL was correctly set in the Redux store and passed to the viewer component.

**4. Network Errors:**
- Network errors related to Axios requests were debugged using the browser's Developer Tools.
- The root cause was identified as CORS policy restrictions, which were resolved by updating the backend configuration.

**5. Non-Serializable Value Detected:**
- Redux Toolkit warned about non-serializable values (like `File` objects) being stored in the state.
- The state was updated to store only serializable values (like URLs) instead of `File` objects.

**6. Error Loading DICOM Image - Missing Image Loader:**
- The DICOM viewer was unable to load the image due to missing image loaders.
- Ensured the `cornerstone-wado-image-loader` was correctly registered and configured with the necessary settings, including setting `cornerstoneWADOImageLoader.external.dicomParser`.

**7. Error Loading DICOM Image - Buffer Read Error:**
- `dicomParser.readFixedString: attempt to read past end of buffer` error was encountered.
- This was resolved by correctly using `cornerstone-wado-image-loader` which is designed to handle DICOM images over HTTP(S).

**8. 404 Not Found Error for DICOM Files:**
- The frontend was trying to fetch DICOM files from a URL that returned a 404 error.
- This was resolved by ensuring that the backend correctly served the files and the frontend formed the correct URLs to access these files.

**9. ENOENT Error - File Not Found:**
- The backend tried to access files in the `dist` directory after compilation, resulting in an `ENOENT` error.
- The file path construction was corrected to use `process.cwd()` to ensure paths are constructed relative to the project root, not the compiled `dist` directory.

