## Navigating to the Data File
First, you need to navigate to the correct data file.
* If you want to navigate directly to the file, it is stored at `public/data/reviews.yml`
* If you would rather search for the file:
    * Click the **find file** button next to the big green **Clone or Download** button at the top of the page on the right-hand side.
    * Type "reviews" into the search bar
    * Click on `public/data/reviews.yml`

## Adding data
1. Click on the pencil icon on the right above the file window to open the editing window.
2. Copy the data template below. 
3. Paste it into the bottom of `reviews.yml`. 
4. Remove the brackets and their contents, and replace it with your place's data.

```
[jane-magically-marvelous-macarons]:
      place-id: [magically-marvelous-macarons]                     
      review-text: [These macarons are magically marvelous!]
      reviewer-name: [Jane Doe]
      number-of-stars: [5]
      dates-visited:
        - [04/29/2017]
        - [07/10/2017]
      review-image-file-name: 
        - [magically-marvelous-macarons-jane-1].jpg
        - [magically-marvelous-macarons-jane-2].jpg
      review-image-alt: 
        - [A plate of beautiful macarons]
        - [Closeup of a pink macaron]
```
5. Make sure you commit your changes ([https://github.com/sparkbox/sparkeats/wiki/Committing-Your-Changes](https://github.com/sparkbox/sparkeats/wiki/Committing-Your-Changes)).

### Data Specifications
* The review key (the first line of your entry) should be your name and then the name of the place with dashes replacing any spaces. No spaces are allowed.
* The place-id needs to match the place key from the places.yml file. If you need to look that up, there are instructions here for finding the places.yml file: [https://github.com/sparkbox/sparkeats/wiki/Adding-a-Place](https://github.com/sparkbox/sparkeats/wiki/Adding-a-Place)
* The number of stars must be a whole number from 1 to 5, with 1 being the worst and 5 being highly recommended
* The dates-visited must be formatted as shown above (mm/dd/yyyy). You may enter up to four.
* The review image files must be named with the place name, your first name (add a last initial if necessary), and then a number (1 for the first image, 2 for the second, etc.). You may add up to four. You can find instructions for adding images here: [https://github.com/sparkbox/sparkeats/wiki/Adding-Images](https://github.com/sparkbox/sparkeats/wiki/Adding-Images)
* The review-image-alt entries must be entered in the same order as the review-image-file-name entries.