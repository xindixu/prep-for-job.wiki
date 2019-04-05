## Flask:
Flask was used to handle all incoming requests and we applied our cached datastore/api requests to the Jinja2 template engine which formats everything embedded in our frontend for Jobs, Salary, Skills and Users's Profile.

## HTML
All the template pages were coded in HTML. The info HTML files of template folder are extracting information from the backend (API or database). The styling of the pages is addressed in the "non-info" HTML files. The base.html has posted of the links regarding bootstrap CSS, jQuery CDN, and other links for fronts and icons. For the main theme of the website is placed in the static folder of in the app folder. We access this for the main theme of the entire website.

```html
  {# Bootstrap CSS #}
  <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css" integrity="sha384-MCw98/SFnGE8fJT3GXwEOngsV7Zt27NXFoaoApmYm81iuXoPkFOJwJ8ERdknLPMO" crossorigin="anonymous">

  {# jQuery CDN (for Bootstrap JS) #}
  <script src="http://code.jquery.com/jquery-3.3.1.min.js" integrity="sha256-FgpCb/KJQlLNfOu91ta32o/NMZxltwRo8QtmkMRdAu8=" crossorigin="anonymous"></script>

  {# Bootstrap JS #}
  <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js" integrity="sha384-ChfqqxuZUCnJSK3+MXmPNIyE6ZbWh2IMqE241rYiqJxyMiZ6OW/JmZQ5stwEULTy" crossorigin="anonymous"></script>
  <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.8.1/css/all.css" integrity="sha384-50oBUHEmvpQ+1lW4y57PTFmhCaXp0ML5d60M1M7uH2+nqUivzIebhndOJK28anvf" crossorigin="anonymous">
  <!--  theme -->
  <link rel="stylesheet" href="/static/css/paper-kit.css">
  <!--     Fonts and icons     -->
  <link href="https://fonts.googleapis.com/css?family=Montserrat:400,700,200" rel="stylesheet" />
  <link href="https://maxcdn.bootstrapcdn.com/font-awesome/latest/css/font-awesome.min.css" rel="stylesheet">
```

## Jinja2
Jinja2 template is a great tool to render variables from the backend to the front since we have complex JSON object responses from the APIs most of the time.

Jinja2 is able to loop through object, extract key-data pairs, apply filters, render content conditionally, and dynamically generate valid HTMLs. Through this way, we make sure that our code is maintainable and easy to understand.

1. loop
```html
  <div class="card-deck mt-5">
    {% for card in card_dict %}
    <div class="card my-4">
      <div class="card-body text-center" onclick="window.location='{{ url_for(card) }}';">
        <div class="card p-3 my-card text-{{card_dict[card][1]}}">
          <span class="fa fa-{{card_dict[card][2]}}" aria-hidden="true"></span>
        </div>
        <h4 class="card-title mb-2 text-{{card_dict[card][1]}}">{{card}}</h4>
        <p class="card-text">{{card_dict[card][0]}}</p>
      </div>
    </div>
    {% endfor %}
  </div>
```

2. conditional rendering
```html
<h2>Hourly Wage</h2>
<!-- TODO: conditional rendering; api request exceed -->
{% if wage.status != 'REQUEST_NOT_PROCESSED'%}
  <p><strong>$ {{wage.Results.series[0].data[0].value}}/hr</strong></p>
{% else %}
<div class="alert alert-warning" role="alert">
  Daily api limit exceeded!
</div>
{% endif %}
```

3. filter
```html
{% for i in range([1,page-3]|max,page)%}
<li class="page-item"><a class="page-link" href="{{ url_for("job", page=i)}}">{{i}}</a></li>
{% endfor %}
```

## CSS
We used Paper UI Kit for styling and theming. Apart from that, we use scoped css to apply styles specific to the components on the page.

Some CSS techniques we used include:
1. crop images to square
```css
.card-img-top {
  position: relative;
  width: 100%;
  padding-top: 100%;
  overflow: hidden;
}

.card-img-top img {
  position: absolute;
  top: 0;
  left:0;
  height: 100%;
}
```
2. grid for layout
```css
  .card-deck {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    grid-gap: .5rem;
  }
```

As for now, we use very little JavaScript. Mostly come with bootstrap or UI kit.

## Bootstrap:
Bootstrap was used to improve the design of the website. Using functions such as carousel, containers and cards, we worked on better highlighting the information on various tabs of the website.
<br>
<br><b>Carousel</b>: Used carousel on the Prep-for-job splash page to and embedded images of all team members displaying certain skills in order to make the website more engaging for the user. A total of five images were embedded in the carousel and the corresponding images were stored in the static sub-folder of the app folder. More about how the images were referenced in the HTML document and mentioned in the HTML section of tools above.

```html
<div id="carouselex" class="carousel slide" data-ride="carousel">
    <ol class="carousel-indicators">
      <li class="active" data-target="#carouselex" data-slide-to="{{0}}"></li>
      {% for i in range(1,5) %}
      <li data-target="#carouselex" data-slide-to="{{i|string}}"></li>
      {% endfor %}
    </ol>
    <div class="carousel-inner">
      <div class="carousel-item active">
        <img class="d-block w-100" src="../static/images/home0.jpg" alt="{{0}}">
      </div>
      {% for i in range(1,5) %}
      <div class="carousel-item">
        <img class="d-block w-100" src="../static/images/home{{i|string}}.jpg" alt="{{i|string}}">
      </div>
      {% endfor %}
    </div>
    <a class="carousel-control-prev" href="#carouselex" role="button" data-slide="prev">
      <span class="carousel-control-prev-icon" aria-hidden="true"></span>
      <span class="sr-only">Previous</span>
    </a>
    <a class="carousel-control-next" href="#carouselex" role="button" data-slide="next">
      <span class="carousel-control-next-icon" aria-hidden="true"></span>
      <span class="sr-only">Next</span>
    </a>
  </div>
```

## Embedded Media

### Images on Splash Page
The images on the splash page were embedded in the carousel section of the page. This was done in the index.html and the main incentive of embedding these images was to engage the user.

```html
<div class="carousel-item active">
    <img class="d-block w-100" src="../static/images/home0.jpg" alt="{{0}}">
</div>
{% for i in range(1,5) %}
<div class="carousel-item">
    <img class="d-block w-100" src="../static/images/home{{i|string}}.jpg" alt="{{i|string}}">
</div>
{% endfor %}
```

All of the images were stored in the static subfolder of the app folder in the main files. The images were accessed using relative path calls in HTML. These images were embedded to showcase several skills that a person can possess, such as writing, coding, skateboarding, driving trucks etc.


### Images on About Page
The images on the about page were embedded in the about.html file of the templates folder. We accessed the pictures of each of the members in the group using a for loop and relative paths that called the images in the static folder in our files.

```html
 <div class="card-img-top">
   <img src="{{ url_for("static", filename="images/" + member.photo + "_photo.jpg") }}" alt="{{ member.name }}">
 </div>
```
