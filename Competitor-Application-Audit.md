**Browser** - **Chrome browser** (_Version 84.0.4147.105 | 64-bit_).<br>
**System** - **MacOS Catalina** (_Version 10.15.5_).<br><br>
This audit was preformed Using the Chrome Developer Tools.<br>
All audits were preformed on chrome using <br><br>
### Competitors site - http://todolistme.net/ 
## Audit Results

![network audit](https://github.com/stephenshields/todo/blob/master/docImages/network-audit.png)
<br>
_Network Preformance_
<br><br>
![memory audit](https://github.com/stephenshields/todo/blob/master/docImages/c-memory.png)
<br>
_Memory Usage_
<br><br>
![performance overview](https://github.com/stephenshields/todo/blob/master/docImages/c-preformance-overview.png)
<br>
_Preformance Overview_
<br><br>
![performance overview](https://github.com/stephenshields/todo/blob/master/docImages/c-preformance.png)
<br>
_Preformance_
<br><br>
**First Contentful Paint** -
_First Contentful Paint marks the time at which the first text or image is painted._<br><br>
**Time to Interactive** -
_Time to interactive is the amount of time it takes for the page to become fully interactive._<br><br>
**Speed Index** -
_Speed Index shows how quickly the contents of a page are visibly populated._<br><br>
**Total Blocking Time** -
_Sum of all time periods between FCP and Time to Interactive, when task length exceeded 50ms, expressed in milliseconds._<br><br>
**Largest Contentful Paint** -
_Largest Contentful Paint marks the time at which the largest text or image is painted._<br><br>
**Cumulative Layout Shift** - 
_Cumulative Layout Shift measures the movement of visible elements within the viewport._<br><br>

***

## Audit Analysis

### Prefromance Recommendations:
* All scripts for google ads should be removed from the header as they're slowing the rest of the site from loading. If not removed completely, they should be moved to the footer to allow the rest of the site to load first. This will increase the time to '**First contentful paint**' as well as '**Time to interactive**'.
* The Facebook and Twitter buttons should be removed completely as their impact on the application outweighs the benefits. Alternativly, the script should be moved to the footer.
* Serve static assets with an efficient cache policy. This will ensure faster loading for return users.
* The application includes front-end JavaScript libraries with known security vulnerabilities 

### Accessibility Recommendations:
* The text on the right side blends into the background which may be difficult for some users to read. More contrast needed.
* **Title** tags needed for the `<iframe>` elements so that it may be read by 'text to speech' and 'screen reader' programs.
* Similarly, **alt** tags should be added to ant `<img>` elements so that they can be read.
* To make the application usable for those who use 'screen readers' **label** tags should be added to all `<input>` elements.
* A **Lang** attribute should be added to the `<html>` element. If a page doesn't specify a lang attribute, a screen reader assumes that the page is in the default language that the user chose when setting up the screen reader. 

### SEO(_Search Engine Optimisation_) Recommendations:
* SSL certificate should be added. An SSL cert will help with indexing on search engines as well as enhanced security.
* A `<meta name="viewport">` tag should be added to optimize the application for mobile screens.
* Displaying images with inappropriate size. Image natural dimensions should be proportional to the display size and the pixel ratio to maximize image clarity. 