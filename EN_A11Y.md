# Accessibility

## Project Description

This project aims to provide an accessible and user-friendly platform for managing and publishing notes. It has been designed with a focus on accessibility and good web development practices. Key features include:

- **Appropriate Colors**: Color palettes have been selected to ensure good contrast and readability, complying with WCAG AA accessibility standards.
- **Responsive and Adaptive Design**: The interface is designed to adapt to any screen size, from mobile devices to desktop monitors. Responsive design techniques have been used to ensure a consistent user experience across all devices.
- **Compatibility with Modern Browsers**: The application is optimized to work on all modern web browsers without requiring special configurations or additional plugins.
- **WCAG AA Compliance**: The application follows WCAG AA accessibility guidelines, ensuring that content is accessible to users with various disabilities.
- **Best Web Development Practices**: Best practices in web development have been followed, including the use of semantic HTML, ARIA roles, and both accessibility and manual testing.
- **Dark Mode**: A dark mode has been implemented to enhance the reading experience in low-light environments, although some aspects are still in development.
- **i18n Support**: The project's API includes support for internationalisation (i18n), currently supporting two languages: English and Spanish. This allows the interface to be accessible to a wider audience, facilitating the use of the platform by users who speak different languages.

The only requirement to use this application is to have a device with a modern web browser, allowing a wide range of users to access and use the platform without issues.

## Issues Found

### Editor.js: Missing Label in Block Switcher

<img width="1512" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-Borrador/assets/132884719/ac19bb83-070e-49ea-b331-9d70d6285167">

It is not possible to conventionally assign the missing 'label' element in this accessibility review because this part of the code is implemented by the Editor.js library. This limitation affects the accessibility of the block switcher.

### Dark Mode Incomplete

Due to limited time, some color contrasts in the dark mode of the page do not meet the minimum standards established in the project: WCAG AA. This will be corrected in future updates to ensure an optimal user experience in all viewing conditions.