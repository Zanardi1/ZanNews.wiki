# Welcome to the ZanNews wiki page!

_ZanNews_ is a news agregator, written in C#, which is small and easy to use. It reads the RSS pages written in XML.

The main features of _ZanNews_ are:
1. Reads any news source, as long as the path to the RSS file is supplied;
2. Provides the user with two choices for news sources: either the ones he chooses or news sources from a default, non-editable library with lots of news sources, from 10 different domains;
3. Gives the user the possibility to skip news sources he does not want to use (only available from the set of the news he enters);
4. Add, edit, reorder and delete news sources (from those entered by the user);
5. 6 options from 3 categories, for a higher customization of the program.

Before getting started, you must know how ZanNews handles its news sources. You can do that [here](https://github.com/Zanardi1/ZanScore/wiki/News-Sources-Types).

The main window program is shown in the following picture:
![Main Window](https://github.com/Zanardi1/ZanScore/blob/master/ZanScore/Wiki%20pics/Main%20Window.PNG)

The main window has three distinct parts:
1. **The main menu**. It is discussed [here](https://github.com/Zanardi1/ZanScore/wiki/Menu);
1. **The grid with the downloaded news**. In this grid will be shown all the downloaded news, no matter their type. To access a news, click on it and it will be shown in the browser on the right. The grid has three columns: 
     1. The news source;
     1. The news title;
     1. The news description.
1. **The browser**. The browser will display the selected news, for the user to read.

The lower part of the main window has a status bar with some helping text and a download bar, to see the progress of the download.