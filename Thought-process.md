This is my initial thought process about what it takes to do this. These thoughts will be turned into code via classes/files.

We need a way of knowing what page we are currently on. Once we know what page we are on we have to get that pages info. Then we have to display it to the user.

Translated: We need a variable ($page) that stores the current page. Should default to home if the requested page is not found. The $page should contain the id, slug, title, description, and content properties necessary for rendering the content. Sounds like a class or classes to me. Maybe a Pages class that holds an array of Page classes. The Page class is where all of your properties should go. Last step, display to user. I would maybe create a folder called view or similar that holds all your "view" files. The Page class might need to have the view file name so you can pull it in.

