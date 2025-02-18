1. Modifica la etiqueta `<html>`:


```html
<html lang="es" class="light">
```

2. Añade este script en la sección `<head>`, justo después de los scripts de Tailwind y Lucide:


```html
<script>
    tailwind.config = {
        darkMode: 'class',
        theme: {
            extend: {
                colors: {
                    primary: {
                        DEFAULT: '#3b82f6',
                        dark: '#60a5fa',
                    }
                }
            }
        }
    }
</script>
```

3. Modifica la clase del `<body>`:


```html
<body class="flex flex-col min-h-screen bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100 transition-colors duration-200">
```

4. Añade el botón de cambio de modo oscuro en la `<nav>` del `<header>`:


```html
<button id="darkModeToggle" class="text-sm font-medium hover:underline underline-offset-4">
    <i data-lucide="sun" class="h-5 w-5 dark:hidden"></i>
    <i data-lucide="moon" class="h-5 w-5 hidden dark:inline"></i>
    <span class="sr-only">Cambiar modo</span>
</button>
```

5. Añade este script al final de tu archivo, justo antes del cierre de la etiqueta `</body>`:


```html
<script>
    // Dark mode toggle functionality
    const darkModeToggle = document.getElementById('darkModeToggle');
    const html = document.documentElement;

    function setTheme(isDark) {
        if (isDark) {
            html.classList.add('dark');
            localStorage.setItem('theme', 'dark');
        } else {
            html.classList.remove('dark');
            localStorage.setItem('theme', 'light');
        }
    }

    // Check for saved theme preference or use system preference
    const savedTheme = localStorage.getItem('theme');
    const systemDarkMode = window.matchMedia('(prefers-color-scheme: dark)').matches;

    if (savedTheme === 'dark' || (!savedTheme && systemDarkMode)) {
        setTheme(true);
    }

    darkModeToggle.addEventListener('click', () => {
        const isDark = html.classList.toggle('dark');
        setTheme(isDark);
    });
</script>
```