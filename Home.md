Welcome to the samurai wiki!

## picture types/places
### background images
Background images spanning the full page with are maintained through the `_data/covers.yml` file.

```
- classname: "bgimage-activities"
  image: "activities.jpg"
```
will generate the following css class

```css
.bgimage-activities{
  background: url(/img/1400/activities.jpg);
}
```

The classname can now be assigned via the `page` variable `coverpicture:`

for example
```
---
title: About Samurai Beach Bungalows
coverpicture: bgimage-activities
---
```
And the corresponding page should now display the assigned image as the backdrop.


### Galleries
Pages can have multiple pictures assigned through the `page` variable `gallery:`, 
which will then be displayed on the page within a gallery

```
---
title: About Samurai Beach Bungalows
coverpicture: bgimage-activities
gallery:
 - name: Description or title of the image
   image: filename
---
```


## Adding new pictures
Image previews need to be generated locally with (jekyll-responsive_image).
Shout out to @lenada to add them for you. Once a picture and its preview versions are in the repository they can be referenced as described above