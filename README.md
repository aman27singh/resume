Project Report: Online Resume Builder
Author: Aman
Reg No. 2460324
Date: September 26, 2025
Project: Online Resume Builder (Single-Page HTML Application)
1. Introduction
This report outlines the development of a responsive, single-page Online Resume Builder application. The primary objective of this project was to provide users with an intuitive interface to create a professional resume by simply filling out a form. The application features a live preview panel that updates in real-time, offering immediate visual feedback. The entire application is self-contained in a single HTML file, utilizing Bootstrap for its responsive framework and vanilla JavaScript for all client-side logic.
2. Features Implemented
The web application successfully delivers a user-centric resume-building experience with the following core features:
2.1. Personal Information Form
A clearly structured form allows users to input their core personal details, including:
● Full Name
● Contact Information (Email, Phone, Address)
● A Professional Summary or Objective
2.2. Dynamic Education & Experience Sections
Recognizing that users have varying levels of experience and education, these sections are dynamic.
● Multiple Entries: Users can add as many work experience or education entries as they need by clicking the "+ Add" buttons.
● Entry Removal: Each entry can be individually removed, providing full control over the resume content.
● Structured Fields: Each entry has dedicated fields for titles (e.g., Job Title, Degree), organizations (e.g., Company, Institution), dates, and descriptions.
2.3. Live Preview Panel
This is the core feature of the application. A side-by-side panel displays a formatted resume that updates instantly as the user types into the form fields. This immediate feedback loop allows users to see exactly how their final resume will look, eliminating guesswork and
 speeding up the creation process.
2.4. Download / Print Option
A prominent "Download / Print Resume" button provides a simple way to export the final resume. This feature leverages the web browser's native print functionality. When clicked, it triggers a print dialog where users can either print directly to a physical printer or, more commonly, use the "Print to PDF" option to save a digital, high-quality copy of their resume.
2.5. Responsive Design
The application is built with a mobile-first approach using the Bootstrap 5 framework.
● On Desktops: The interface uses a two-column layout, showing the form and the preview side-by-side for an optimal editing experience.
● On Mobile Devices: The layout stacks into a single column, with the form presented first, followed by the preview panel below. This ensures a seamless and usable experience on any screen size. The print styles are also configured to ensure only the resume content is exported.
3. Technical Implementation
The application is built entirely within a single resume_builder.html file, demonstrating efficient use of front-end technologies.
3.1. HTML Structure
The page is divided into two main columns using Bootstrap's grid system (.row and .col-*).
● The left column contains all the <form> elements, organized into logical sections.
● The right column contains the <div> for the resume preview, with specific id attributes on
elements (#preview-name, #preview-experience, etc.) to make them targetable by JavaScript.
3.2. CSS Styling
Custom CSS is embedded in a <style> tag to achieve the desired look and feel.
● Layout & Aesthetics: Styles define the appearance of the form and preview sections, using shadows and padding to create a clean, card-like design.
● Typography: The 'Lato' font is imported from Google Fonts for a modern, readable appearance in the UI, while a classic serif font is used for the resume preview itself.
● Print Styles (@media print): A crucial set of CSS rules ensures that when the user prints the page, only the resume preview is visible. All other elements, like the form and buttons, are hidden, resulting in a clean, professional document.
3.3. JavaScript Logic

 All interactivity is powered by vanilla JavaScript within a <script> tag at the end of the body.
● Real-Time Updates: An onkeyup event is attached to every form input. This event calls a central updatePreview() function, which reads the current value from every form field and updates the innerText or innerHTML of the corresponding element in the preview panel.
● Dynamic Sections: addExperience() and addEducation() functions dynamically create and inject new HTML form snippets into the document. A counter variable keeps track of the number of entries to assign unique IDs.
● DOM Manipulation: The logic heavily relies on document.getElementById() and insertAdjacentHTML() to manage the dynamic creation and updating of content.
● Print Functionality: The download button's onclick event simply calls window.print(), leveraging the browser's built-in capabilities.
4. How to Use the Website
1. Open the File: Launch the resume_builder.html file in a web browser.
2. Fill the Form: Enter your personal details, professional summary, work experience,
education, and skills in the form on the left.
3. Add Sections: Click the "+ Add Experience" or "+ Add Education" buttons to add more
entries as needed.
4. Watch the Preview: Observe the resume panel on the right update in real-time with
every keystroke.
5. Download: Once you are satisfied, click the "Download / Print Resume" button. In the
print dialog, select "Save as PDF" to get a digital copy.
5. Conclusion
This project successfully demonstrates the creation of a practical and user-friendly web application using fundamental front-end technologies. By combining the responsive layout capabilities of Bootstrap with the power of vanilla JavaScript for real-time DOM manipulation, the Online Resume Builder provides a seamless and efficient tool for users to create professional-looking resumes.

   
   
 
