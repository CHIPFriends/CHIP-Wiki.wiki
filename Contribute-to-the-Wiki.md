| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


(source: https://web.archive.org/web/20200208065945/http://www.chip-community.org:80/index.php/Contribute\_to\_the\_Wiki)



















# Contribute to the Wiki





















This is not an exhaustive description of all features. It is intended to
get you reasonably productive with mediwiki. As with many sophisticated
software packages, there is more than one way to do things. This page
shows how the author uses the WIki, which may not be the most advanced
or efficient way. But it seems to work.

One thing to keep in mind: nobody owns any of the pages on this Wiki. If
you create a page, great\! We appreciate it. But as soon as you hit
"save page", you lose control over it. It is *expected* that others will
make changes to your page in an attempt to improve it. You may not agree
that a person's changes are improvements. Rather than just un-doing
them, try to understand what that person was trying to accomplish, and
feel free to re-edit the page, making your own changes which accomplish
the same thing as the previous editor, but do it better.

Similarly, if you see somebody else's page that you want to edit, don't
ask for permission. You don't need permission; all you need is an idea
for improving it.

  





## Contents



  - [1 Create an
    account](#Create_an_account)
  - [2 Page
    names](#Page_names)
  - [3 Creating a
    new page](#Creating_a_new_page)
  - [4 Links to
    other wiki pages](#Links_to_other_wiki_pages)
  - [5 External
    links](#External_links)
  - [6
    Sections](#Sections)
      - [6.1
        Sub-sections](#Sub-sections)
  - [7 Bullet
    lists](#Bullet_lists)
  - [8 Itallics and
    bold](#Itallics_and_bold)
  - [9 Fixed-width
    font](#Fixed-width_font)



  

# Create an account

There's a trick to it. Read [our high-tech anti-bot
captcha](/web/20200208065945/http://www.chip-community.org/index.php/Our_high-tech_anti-bot_captcha "Our high-tech anti-bot captcha")
page ALL the way to the end.

  

# Page names

Every page has a name. For example, this page is named "Contribute to
the Wiki". Page names must be unique (i.e. you can't have two pages with
the same name).

  

# Creating a new page

Start by finding a page that you want to link to the new page. For
example, if you want to create a new "how to" page, start by editing the
[Main
Page](/web/20200208065945/http://www.chip-community.org/index.php/Main_Page "Main Page")
and creating a link to your page. Follow the general model with the
existing links. Think of a good page name, like maybe "How to make a
death ray with CHIP", and code it like this:

Which comes out like this:

  - [How to make a death ray with
    CHIP](/web/20200208065945/http://www.chip-community.org/index.php?title=How_to_make_a_death_ray_with_CHIP&action=edit&redlink=1 "How to make a death ray with CHIP (page does not exist)")
    - instructions for making a laser-based orbital death ray.

**Save the page** and scroll down to your new entry. Is the link colored
blue? Somebody beat you to that name. Go ahead and click it to see that
person's take on death rays. Then re-edit the [Main
Page](/web/20200208065945/http://www.chip-community.org/index.php/Main_Page "Main Page")
and try a different name.

But if the link is red, it means that there is no existing page by that
name. Click the red link to create the page. (Do me a favor and don't
create that particular page.)

  

# Links to other wiki pages

To create a link to a page on *this* wiki, enclose the page name in two
sets of square brackets. For example:

Which comes out like this:

Note that you cannot use this method for links to *other* wikis (like
Wikipedia). For that, see [\#External links](#External_links).

Note that it uses the page name as the link text. Sometimes you want to
have the link text different from the page name. In that case, use a
"pipe" character (|) to separate the page name from your desired text:

Which comes out like this:

It's always a good idea, before saving your page, to do a "show
preview". If any of your page links show up red, that means no page by
that name exists yet. Which is fine, if that is what you meant to do;
clicking the red link lets you create that page. But if you meant to
link to an existing page, then it should have been blue. Check the exact
spelling.

  

# External links

For links to web pages external to this wiki, the easiest way is to just
type the link:

Which comes out like this:

Note that it uses the URL as the link text. Sometimes you want to have
the link text different from the page name. In that case, use a space
(not pipe) to separate the URL from your desired text:

Which comes out like this:

Note that if you mis-type the URL, it will not show up red. Best to
cut-and-paste it.

  

# Sections

A page can be organized with sections. It can also have a
table-of-contents of the section titles that are clickable links.

A major section is coded with a single equals sign. For example, this
"Sections" section is coded like this:

Note that if you have more than 2 or 3 sections, the wiki software will
automatically include a table of contents. If you don't want one,
include as the first line:

Note that there are *two* underscore characters in a row before and
after the "NOTOC", and there are no spaces anywhere.

Alternatively, maybe you do want one, but you want it in a different
place. In that case, include this line in the spot where you want the
table:

  

## Sub-sections

A main section can be further broken down into sub-sections by using
double equals signs. For example, this "Sub-sections" sub-section is
coded like this:

You can have sub-sub-sections by using triple equals signs, etc. I'm not
sure how far you can go, but I can't imagine needing more than three
levels of nesting.  :-)

  

# Bullet lists

A bullet list is coded with a single star:

Which comes out like this:

  - Death by rays.
  - Control of orbital platforms.

You can use double-star to have a nested bullet list:

Which comes out like this:

  - Death by rays.
      - Laser
      - Gamma
  - Control of orbital platforms.
      - RPi
      - CHIP

  

# Itallics and bold

Use double single-quote marks for itallics, and triple single-quote
marks for bold, and quintiple (5) for both:

Which comes out like this:

  

# Fixed-width font

It is common to use a fixed-width font to show computer input/output
that a user might type/see. A common way to do it with Mediawiki is
preceding each line with a space. I prefer to use the HTML tags for
pre-defined text:

Which comes out like this:

Note that this also prevents mediawiki from interpreting markup (e.g.
the URL is not clickable).





