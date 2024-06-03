# Standards and Autoformatters

## PSR-12

PSR-12 is a coding style guide and a coding standards specification for PHP, developed by the PHP Framework Interop Group (PHP-FIG). PSR stands for PHP Standard Recommendation.

The aim of PSR-12 is to provide a set of standard coding rules for PHP that promote readability and code consistency across different projects and teams. Some of the rules in PSR-12 include how whitespace should be formatted, how variables and classes should be named, how files and classes should be organized, among other things.

The back-end code is verified and complies with the mentioned standards.

<img
  src="https://github.com/tianqueal/Proxecto-DAW-Borrador/assets/132884719/80e1785c-1ebf-4f9f-b520-ee5574fec3c1"
  width="400px"
  alt="PHP FIG Logo"
  title="PHP FIG Logo"
/>

## ESLint + JSX A11y

In React development, although there are no strict rules for code style, certain widely recognized standards have been adopted to ensure code quality and accessibility.

ESLint is a linting tool for JavaScript that is used to identify and report patterns in ECMAScript/JavaScript code that could lead to errors or inconsistencies. ESLint is highly customizable, allowing developers to enable or disable specific rules according to the needs of their project.

JSX A11y is an ESLint plugin used specifically to improve accessibility in React's JSX code. This plugin includes a set of rules that help identify and fix potential accessibility issues.

In addition to ESLint and JSX A11y, there are other code style standards like Standard and Airbnb. However, the choice of rules to follow largely depends on the specific needs of each project and the preferences of the development team. In this project, this combination has been chosen to ensure clean, accessible, and high-quality code.

<img
  src="https://github.com/tianqueal/Proxecto-DAW-Borrador/assets/132884719/bebed28d-6f80-44f0-87c7-4f8d4faa2d98"
  width="500px"
  alt="ESLint and React Logos"
  title="ESLint and React Logos"
/>

## Prettier TailwindCSS Plugin

This plugin enhances compatibility between Prettier and Tailwind CSS. Prettier can effectively format code that uses Tailwind CSS utility classes. This ensures that Prettier's code formatting and Tailwind CSS's design utilities work in harmony, improving code readability while maintaining Tailwind CSS functionality.

<img
  src="https://github.com/tianqueal/Proxecto-DAW-Borrador/assets/132884719/f280a354-5f9a-4404-8fdb-808ba5516a99"
  width="500px"
  alt="Prettier TailwindCSS Class Sorting"
  title="Prettier TailwindCSS Class Sorting"
/>

## The 80-column rule

The 80-column rule has been a programming convention, which suggests breaking lines of code after 80 characters. Although it is not as necessary nowadays due to larger screens, it still helps with readability and code maintenance.

<img width="276" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/9328f631-f132-4523-93ca-0b8bdbcb5ed9">

## WCAG AA

The WCAG (Web Content Accessibility Guidelines) are a set of guidelines designed to make web content more accessible to all people, including those with disabilities. The AA level of the WCAG is one of the three levels of compliance, ensuring significant accessibility without being too restrictive on design.

The AA level focuses on improving accessibility in key areas such as color contrast, site navigation, and the functionality of content without relying solely on visual elements. For example, it ensures that text has sufficient contrast with the background to be readable for people with low vision and that site navigation is clear and operable using both the keyboard and assistive technologies.

Complying with the AA level of the WCAG is not only an ethical imperative but also a legal one in many countries. This ensures that the project is accessible to a broader audience, providing an inclusive and equitable experience for all users.

<img
  src="https://github.com/tianqueal/Proxecto-DAW-Borrador/assets/132884719/8872ca6b-7a0e-4588-820a-910418d31429"
  width="300px"
  alt="W3C WCAG AA"
  title="W3C WCAG AA"
/>

# References

- [GitHub ESLint Plugin JSX A11y: Installation and documentation of the plugin](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y)
- [PHP-FIG PSR-12: Documented standard](https://www.php-fig.org/psr/psr-12/)
- [McLibre PHP CS Fixer: Rules and sections of the standard](https://www.mclibre.org/consultar/php/otros/vsc-php-cs-fixer.html)
- [GitHub PHP CS Fixer: Installation and documentation of the tool that facilitates local verification of the standard in the project](https://github.com/PHP-CS-Fixer/PHP-CS-Fixer)
- [TailwindCSS: Quick start for the automatic class formatter](https://tailwindcss.com/blog/automatic-class-sorting-with-prettier)
- [W3C WCAG2AA](https://www.w3.org/WAI/WCAG2AA-Conformance)
- [The 80/120 column soft margin rule - Medium](https://medium.com/@carlo.michaelis/the-80-120-column-soft-margin-rule-979526742197#:~:text=The%2080%2Dcolumn%20rule%20is,columns%20%5B1%2C2%5D.)