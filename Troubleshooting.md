## Common Issues and Solutions

If you encounter any issues while using the "View Exports SVG" extension, check the following troubleshooting guide for possible solutions. We've compiled a list of common problems users may face along with detailed steps to resolve them.

### 1. **Extension Not Detecting SVG Icons**

**Issue:** The extension is not recognizing SVG icons in your code files.

**Solution:**
- Ensure that your code files (JS, JSX, TS, TSX) contain valid SVG components.
- Check the [SVG SUPPORT](https://github.com/JairTorres1003/JT-View-Exports-SVG/blob/main/SVG%20SUPPORT.md) guidelines to ensure your SVG components meet the extension's criteria.

### 2. **Panel Not Opening**

**Issue:** The panel with SVG icons is not opening as expected.

**Solution:**
- Use the command palette (Cmd + Shift + P) to manually open the panel by selecting "View SVG Exports 🔍."
- Ensure that you are in a valid workspace with relevant code files.

### 3. **Error Messages During Analysis**

**Issue:** Error messages appear during the analysis of code files.

**Solution:**
- Revise los mensajes de error en la consola del desarrollador accesible a través de la paleta de comandos (`Ctrl+Shift+P` or `Cmd+Shift+P`) -> `Developer Tools`.
- Check for syntax errors or incorrect usage of SVG components in your code.

### 4. **Icons Not Displaying in Panel**

**Issue:** Icons are not displayed in the panel even though the analysis completes successfully.

**Solution:**
- Ensure that the SVG components use only supported SVG tags (refer to the [SVG SUPPORT](https://github.com/JairTorres1003/JT-View-Exports-SVG/blob/main/SVG%20SUPPORT.md) guidelines).
- Confirm that the declared properties in SVG components are used correctly.

## Still Having Trouble?

If your issue persists or you encounter a problem not covered in this guide, please [open a new issue](https://github.com/JairTorres1003/JT-View-Exports-SVG/issues) on the GitHub repository. Provide detailed information about the problem, including error messages and steps to reproduce, so that we can assist you more effectively.

Thank you for using "View Exports SVG," and we appreciate your feedback in improving the extension!

---
