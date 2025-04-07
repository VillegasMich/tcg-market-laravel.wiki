# Laravel Pint

Laravel Pint is a simple, zero-configuration PHP code formatter that ensures your Laravel project's code adheres to best practices and standards. It is built on PHP-CS-Fixer and is optimized for Laravel, making it a great choice for maintaining a clean and consistent codebase. Instead of manually formatting your code, you can use Pint to automate the process, saving time and effort.

One of the key reasons to use Laravel Pint is its ability to enforce PSR-1, PSR-12, and Laravel-specific coding standards. This ensures that all developers working on a project follow the same formatting rules, leading to better collaboration and more maintainable code. Additionally, Pint helps eliminate unnecessary discussions about code style in pull requests, allowing teams to focus on actual logic and functionality.

Using Pint is particularly useful during development when writing new features. Developers can run Pint periodically to keep their codebase clean, preventing style-related issues from accumulating over time.
Before submitting code for review, it is a good practice to run Pint to ensure consistency and readability. This makes code reviews more productive by reducing the number of trivial comments related to formatting. 

You can format your project by running:

`./vendor/bin/pint`

We recommend running the formatted now and then during development, but it is mandatory to use it before making a pull request. A GitHub action will run pint, but only to check if it generates errors; it will not apply the changes.