## Navigating to the Data File
First, you need to navigate to the correct data file.
* If you want to navigate directly to the file, it is stored at `public/data/places.yml`
* If you would rather search for the file:
    * Click the ***find file*** button next to the big green ***Clone or Download*** button at the top of the page on the right-hand side.
    * Type "places" into the search bar
    * Click on `public/data/places.yml`

## Adding data
1. Click on the pencil icon on the right above the file window to open the editing window.
2. Copy the data template below. 
3. Paste it into the bottom of `places.yml`. 
4. Remove the brackets and their contents, and replace it with your place's data.

```
[magically-marvelous-macarons]:
      place-name: [Magically Marvelous Macarons]                     
      city: [Pittsburgh]
      state: [PA]
      address: [123 North Main Street]
      phone: [(222) 333-4444]
      place-image: [magically-marvelous-macarons].jpg
      place-image-alt: [Magically Marvelous Macarons]
      place-url: [http://www.magicallymarvelousmacrons.com]
      place-website-display: [www.magicallymarvelousmacrons.com]
```
5. Make sure you commit your changes ([https://github.com/sparkbox/sparkeats/wiki/Committing-Your-Changes](https://github.com/sparkbox/sparkeats/wiki/Committing-Your-Changes)).
6. Don't forget to add your review! ([https://github.com/sparkbox/sparkeats/wiki/Adding-a-Review](https://github.com/sparkbox/sparkeats/wiki/Adding-a-Review)). **🚫 review entered = 🚫 place displayed**

### Data Specifications
* The place key (the first line of your entry) should be the name of the place with dashes replacing any spaces. No spaces are allowed.
* The city should be the metro area. For example, if you're adding a restaurant that's located in Centerville, use Dayton instead.
* The phone number must be entered as shown above, with the area code inside parentheses and a dash between the first three digits and the last four.
* For the place-image, all you need to enter is the name of the image file and the file extension. Instructions for adding your image are located here: https://github.com/sparkbox/sparkeats/wiki/Adding-Images
* The place-url should include the http(s)