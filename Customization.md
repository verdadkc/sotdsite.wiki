## Design Philosophy

The sotd.fun (SF) site is an exercise in designing a user workflow. Different users will have different preferences, so the ideal would be to allow users to specify their preferences.

A common way websites do this is to have users authenticate with the site. The site then stores user preferences by userID, generally in a database. This makes sense for large commercial sites, but it would be egregiously complicated and expensive to for a hobby site such as SF. Fortunately there is another way: url parameters and browser bookmarks.

## Customizing order of presentation 

The SF site presents the user with a sequence of choices among shaving product categories. In the initial release, SF choose a particular fixed order.  Some users asked whether a different order might be possible.  That seemed like an excellent idea. Done.

Here's how to change the order of presetation.  The idea is to encode your choice as a string, and pass that string to the site via the url.  Let's drill down. At time of writing the site contemplates six product categories: 'brush', 'lather', 'razor', 'blade', 'postshave', and 'moar postshave'. First we want to represent each category by a single character, as follows.

* L designates lather
* R designates razor
* B designates brush
* b designates blade
* P designates postshave
* M designates 'moar postshave'

Notice that uppercase vs lowercase matters. BTW, expect more product categories soonish.

Suppose you would like the product order to be [razor, blade, brush, lather, postshave, moar postshave]
Then the string you need is **RbBLPM**.

The way you pass that choice to the site is to use the url https://sotd.fun/?order=RbLPM

Another example. Suppose you are a minimalist: razor, brush, and lather suffice for you. Then maybe you want https://sotd.fun/?order=RBL.

## Choosing whether to display the date
If you want your sotd post to display a date, you can specify this via another url parameter. You have two choices, as below.

* https://sotd.fun/?date=D
* https://sotd.fun/?date=d

The uppercase D gives a long form date, for example 'Wed Feb 08 2023'.
The lowercase d gives a short form date, say '2/8/2023'

Date presentation is opt-in. Absence of a valid date parameter defaults to not displaying a date.

## Syntax for passing multiple url parameters.
A question mark begins the query string, pairs of the form parm=value are separated by '&' symbols. For example, suppose you want to control order of presentation and also display a date:

* https://sotd.fun/?date=d&order=RbLB

## Saving your preferences
It would be tedious to have to type the url parameters every time you visit sotd.fun, but there is no need to do so. Just bookmark the url including the parameters and you're good.

