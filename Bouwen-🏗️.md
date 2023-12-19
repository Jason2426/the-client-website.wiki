## Inhoud 📝 
1. Begin 
2. Custom properties 
3. Font inladen 
4. Header styling
5. Main styling

## Begin 🔰 
Ik ben begonnen met het schrijven van de HTML elementen voor de homepage die op de pagina zouden gaan komen. 
> HTML First is a set of principles that aims to make building web software easier, faster, more inclusive, and more maintainable
``` html 
<body>
    <header>
        <logo>
            <h3>H&F Calculator</h3>
        </logo>
        <nav>
            <i class="fa fa-bars toggle"></i>
            <!-- <ul>
                <li><a href="#">Home</a></li>
                <li><a href="#">About us</a></li>
                <li><a href="#">Login</a></li>
                <li><a href="#">Signup</a></li>
            </ul> -->
        </nav>
    </header>

    <section>
        <h1>Get an insight of your hand & footprint.</h1>
        <p>Welcome to the hand & footprint calculator, by entering data we can give you a clear insight of your current
            hand & footprint. After we have collected enough data we will give you access to your own personalized
            dashboard.</p>
        <a href="#"><button>Start Calculation</button></a>
        <p>With just a few minutes of your time, learn about how you can contribute to impact projects to be aligned
            with Paris Agreement goals.</p>
        <img src="assets/logo-H&F.png" class="earth-style">
    </section>
</body>

```
## Custom properties 
Na de HTML geschreven te hebben ben ik begonnen met het toevoegen van custom properties volgends de styleguide. Van Jesse heb ik geleerd dat je ook custom margins kan toevoegen en dat wel degelijk handig is. 
> Custom properties allow a value to be defined in one place, then referenced in multiple other places so that it's easier to work with. Another benefit is readability and semantics.

``` css

:root {
  /* Colors */
  --primary-bg-color: #272932;
  --secondary-bg-color: #383A47;
  --primary-color: #947EB0;
  --secondary-color: #519879;
  --accent-color: #FB8B24;

  /* Font */
  --bold-font: 'HaltonBold', sans-serif;
  --semiBold-font: 'Light', sans-serif;
  --regular-font: 'HaltonRegular', sans-serif;
  --light-font: 'HaltonLight', sans-serif;
  --text-color: #ECF8F8;

  /* Margins */
  --primary-spacing: 1em;
  --secondary-spacing: 2em;
}

```