# Create new project
`rails new project_name -d postgresql --css tailwind --javascript esbuild`

# Tailadmin
1. change code on app/views/layouts/application.html.erb from `<%= stylesheet_link_tag :app, "data-turbo-track": "reload" %>` to `<%= stylesheet_link_tag "application", "data-turbo-track": "reload" %>`
2. download from https://tailadmin.com/download
3. choose html bundle
4. extract in local
5. copy [extracted_folder]/src/css/style.css to app/assets/stylesheet/tailadmin.css
6. move 4 first line of codes from app/assets/stylesheet/tailadmin.css to the **top** app/assets/stylesheet/application.tailwind.css
```
@import url("https://fonts.googleapis.com/css2?family=Outfit:wght@100..900&display=swap")
layer(base);

@import "tailwindcss";
```
7. add `import "./tailadmin"` to app/assets/stylesheet/application.tailwind.css
8. copy [extracted_folder]/src/js to app/javascript/tailadmins
9. add `import "./tailadmins/index"` to app/javascript/applications.js
10. remove line `import "../css/style.css";` from app/javascript/tailadmins/index.js
11. move 3 first line of codes from app/javascript/tailadmins/index.js to app/assets/stylesheet/tailadmin.css. don't forget add "@" before import
```
import "jsvectormap/dist/jsvectormap.min.css";
import "flatpickr/dist/flatpickr.min.css";
import "dropzone/dist/dropzone.css";
```
12. change line 2 on app/javasript/tailadmins/components/map-01.js from `import "jsvectormap/dist/maps/world";` to `import "jsvectormap/dist/maps/world.js";`
13. build with `yarn add jsvectormap flatpickr dropzone alpinejs apexcharts @alpinejs/persist @fullcalendar/core @fullcalendar/daygrid @fullcalendar/list @fullcalendar/timegrid @fullcalendar/interaction`
