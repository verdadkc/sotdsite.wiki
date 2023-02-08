## Design Philosophy

The sotd.fun (SF) site is an exercise in designing a user workflow. Different users will have different preferences, so the ideal would be to allow users to specify their preferences.

A common way websites do this is to have users authenticate with the site. The site then stores user preferences by userID, generally in a database. This makes sense for large commercial sites, but it would be egregiously complicated and expensive to for a hobby site such as SF. Fortunately there is another way: url parameters and browser bookmarks.

## A specific illustration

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

It would be tedious to have to type the order parameter every time. Just bookmark it and you're good.

Play around with forming your own order strings, you won't break anything.
