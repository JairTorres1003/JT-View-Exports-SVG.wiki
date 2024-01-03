The "View Exports SVG" extension is designed to simplify the exploration and management of SVG icons within your React projects in your Visual Studio Code workspace. Follow these steps to make the most of its features:

### 1. **Select Files:**
   - Choose one or more files containing SVG icons in your Visual Studio Code workspace. (Refer to [SVG SUPPORT](https://github.com/JairTorres1003/JT-View-Exports-SVG/blob/main/SVG%20SUPPORT.md) for details on supported SVG icon component types))

  > [!NOTE]
  > The extension is designed for use in `.js`, `.jsx`, `.ts`, and `.tsx` files.

### 2. **Access the Extension:**
   - **Option 1: File Explorer**
     - Right-click on the selected files in the file explorer and in the context menu, choose the "View SVG Exports 🔍" option.

       <img width="483" alt="Access Option 1" src="https://github.com/JairTorres1003/JT-View-Exports-SVG/assets/83931760/49a4d407-02f8-45a4-a0c1-d1e6003e6aed">

   - **Option 2: Code Editor**
     - Open the context menu within the code editor and choose the "View SVG Exports 🔍" option.

       <img width="483" alt="Access Option 2" src="https://github.com/JairTorres1003/JT-View-Exports-SVG/assets/83931760/bcda6a3b-a90a-4efc-8733-aa1324c3ff4c">

   - **Option 3: Command Palette**
     - Open the command palette using the keyboard shortcut `Ctrl+Shift+P` or `Cmd+Shift+P`.
     - Select "View SVG Exports 🔍".

       <img width="483" alt="Access Option 1" src="https://github.com/JairTorres1003/JT-View-Exports-SVG/assets/83931760/3ab206be-5a62-4d14-b859-97f70e4b0022">

     - In the panel opened by the command palette, you can upload specific files containing SVG icons.
       - The panel will have the option to "Upload or drop a file right here."
       - After selecting the files, click "EXTRACT ICONS SVG".

         <img width="686" alt="Captura de pantalla 2024-01-03 a la(s) 5 29 17 p m" src="https://github.com/JairTorres1003/JT-View-Exports-SVG/assets/83931760/3ab62981-a49c-4085-87e8-ff53d263de6f">


### 4. **Explore the Panel:**
   - A panel will appear, showcasing all the SVG icons found in the selected files.

     <img width="1024" alt="Captura de pantalla 2024-01-03 a la(s) 5 43 23 p m" src="https://github.com/JairTorres1003/JT-View-Exports-SVG/assets/83931760/8566ca4d-a7a8-42a4-9812-4c3a41ab317c">

### 5. **Search Icons:**
   - Utilize the search bar in the panel to filter icons based on their names.

### 6. **Copy Icon Names:**
   - Click on an SVG icon to copy its name to the clipboard.

### 7. **Customize with Playground:**
   - If desired, navigate to the Developer Tools panel to access the Playground. The panel opens by clicking the button located in the top-right corner of the panel.
   - Experiment with customizing the icon using various props defined in the component.

     <img width="1024" alt="Captura de pantalla 2024-01-03 a la(s) 5 51 45 p m" src="https://github.com/JairTorres1003/JT-View-Exports-SVG/assets/83931760/2d7cf820-fc94-44a4-b366-508f9ed4f9cd">

  > [!NOTE]
  > **Accessory Props:**
  > - Keep in mind that the accessories of the SVG icon are the properties defined in the component. For example:
  >   ```js
  >   export const CircleBlue = ({color = 'blue', size = 24}) => (
  >     <svg width={size} height={size} xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'>
  >       <circle cx='50' cy='50' r='40' fill={color} />
  >     </svg>
  >   );
  >   ```

### 8. **Validated SVG Components:**
   - The extension supports various aspects of SVG validation, ensuring correct usage of exported components. This includes validation of exported components, fragments, the `xmlns` attribute, declared properties, and support for Framer Motion.

### 9. **Supported SVG Tags:**
   - The extension validates SVG components against a list of supported SVG tags. Refer to the [SVG SUPPORT](https://github.com/JairTorres1003/JT-View-Exports-SVG/blob/main/SVG%20SUPPORT.md) documentation for a comprehensive list of supported tags.

Now you are ready to efficiently manage your SVG icons with the "View Exports SVG" extension. Experiment with different features, and make icon exploration a breeze in your projects.