Welcome to the Aristodemo wiki!

These are work in progress note for this project, things to look into and to do. 

* [Project Structure](structure)
* [Markup](markup)

* things in use now, which will require updating the resources needed and where they point in the template transformation
  * bootstrap
  * openseadragon
  * modified EpiDoc sample xslt


* bibliografia da zotero. GLI HANDLE DI BIBLATEX SONO TUTTI ANDATI PERDUTI NELL'IMPORTAZIONE IN ZOTERO.
  * trasformare in ptr i riferimenti nel testo e specificare il codice che richiama la bibliografia in Zotero per stampare bibliografia.html e per rendere i ptr nel testo
* to display I use XSLTs which are offline and bootstrap carusel theme modified. [Notes on how to display](display)
*importing epidoc xslt this should handle subtypes of divs, but I am not sure whether it looks at the p instead of at the paragraphs.       
* lb are nor meaningful i think but the apparatus notes need to be connected one way or the other (@ref and @xmlid?) then I need to transform also the @ref in xml:id in the apparatus in backlinks if boilerplate does not do it.                        
* print div dot p numbers before each section and paragraph     
* handle LABEL   
*  dispaly references to parts of text     
* display apparatus notes (done with standard)
*     alter font to handle greek in css    
* handle image mapping         
* why is that not UNICODE?!?!?!
* allinea la traduzione su una seconda colonna a destra del testo con l'opzione per visualizzarla in una delle lingue disponibili (per ora solo italiano, poi anche inglese e magari tedesco, un bel dì)         
* includi microcronologia marcata nel testo e ripresa da TimeLine JS come in Marmor Parium    
*     Javascript to omit all diacritics and leave only the text        
*  each div type section or at each pb there should be a row in the html (if html is needed)    
*      distinguish render or @source and @resp in Apparatus    
* order readings in alphabetical order, but give priority to #P
* change ids for text parts to CTS URNS in all parts

support is not supported by the template...