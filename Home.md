The SingaporeCSS website is hosted on GitHub, because we are an organisation with an operating budget of zero dollars. The site itself is built with Jekyll (don't judge), and makes use of Jekyll's out-of-the-box [data files](https://jekyllrb.com/docs/datafiles/) for most of the information management. Styles are written in `.scss` files and will be compiled with Gulp (^v.4). Because we continously strive to be the most anyhowly meet-up in Singapore, the `package.json` file is always updated with the latest dependencies, just because. You can use [npm-check-updates](https://www.npmjs.com/package/npm-check-updates) from your command line to do this.

## For updating website with monthly recaps

If you don't really care about the architecture of the site or Jekyll in general but need to update the website with meetup recaps or something, this section will suffice. Basically, how the site is set up, the latest blog post's content will be displayed on the home page by default.

Usually, when the meetup is over, and Engineers.SG releases the videos, we will do a meetup recap. The steps are as follows:
1. Create a post for the next month's Talk.CSS
2. Update the `speakers.yml` file in the *_data* folder
    - You only need to add a new entry for a speaker who has never spoken at Talk.CSS before
    - The format for a speaker entry is as follows:
        ```
        39:
          SPEKAER_SHORTCODE:
              name: "SPEAKER_NAME"  // Speaker's full name
              twitter: "SPEAKER_TWITTER_ACC"  // Speaker's twitter account, if not, GitHub also supported, otherwise just delete the field
              shortcode: "SPEAKER_SHORTCODE"  // Used as a reference key in the meetups.yml file, should match the string used 1 level up 
              bio: "SPEAKER_BIO"  // Ask speakers for it, if they don't provide, improvise and write it yourself
        ```
    - On the *Speakers* page, there is a count of total speakers which reads from this file. So if you change the format, check if you broke anything.

3. Update the `videos.yml` file in the *_data* folder
    - The format for upcoming meetups are as follows:
        ```
        TALK_SHORTCODE:
          title: "TALK_TITLE"
          link: "YOUTUBE_URL"
          shortcode: "TALK_SHORTCODE"
          description: "TALK_DESCRIPTION"
        ```
        
4. Update the `meetups.yml` file in the *_data* folder
    - The format for upcoming meetups are as follows:
        ```
        39:
          speakers:
            - ref: mystery
            - ref: mystery
        ```
        By default, choosing mystery will put the blue kittencorn as the generic placeholder for speakers
    - For completed meetups, the format is as follows:
        ```
        38:
          colour:
            name: CSS_COLOUR_NAME
            hex: "#XXXXXX"
            rgba: rgba(XXX, XXX, XXX, 1)
            text: "#fff"  // only required if the colour of the month is a dark colour
          videos:
            - ref: sXX01
            - ref: sXX02
          speakers:
            - ref: SPEAKER_SHORTCODE
        ```
     
Blog posts exist in the *_posts* folder and are titled in numerical order. File naming convention is based on the Jekyll default, so for example, the entry for Talk.CSS #39 would look like this:
```
2019-04-25-39.markdown
```
The date is the date of creation of the post, not the actual date of the meetup. All posts contain the following front matter:
```
---
layout: post
title: "Talk.CSS #XX"
date: YYYY-MM-DD 19:00:00 +0800
location: VENUE_FOR_THE_MONTH
event-date: YYYY-MM-DD 19:00:00 +0800
categories: meetup
event-id: EVENT_ID_FROM_MEETUP.COM
meetup: XX
novideos: true
---
```
- `layout` is a Jekyll default which determines which template your post/page is using. Use `post` for this value.
- `title` is self-explanatory, use the meetup count for this.
- `date` is the date which you created the post, can leave the time as is and just update the date value.
- `location` would be the venue for the month, but if you haven't found one, can use “TBC”.
- `categories` can remain unchanged perpetually.
- `event-id` is the meetup.com ID generated when you create a new meetup. It's a 9-digit number, and can be found at the end of your meetup URL.
- `meetup` is additional front-matter to indicate the meetup count, and will be used in other places. Number should match that of the title.
- `novideos` is a boolean to indicate if there are videos for the meetup or not, can also be an indicator of whether the meetup has taken place or not, because no meetup then no videos. If there are videos and you want them displayed, just remove this line altogether

For additional information, kindly refer to [documentation on Jekyll posts](https://jekyllrb.com/docs/posts/)

## Site overview

| Title | Path | Accessible from | Location in project |
|----------------------|------------------------------------------------------------------|------------------------------------|--------------------------------|
| Home | / | Site URL, Site logo | /index.html |
| About | /about | Navigation bar | /_pages/about.md |
| Platform status | /platform-status | Navigation bar | /_pages/platform.md |
| Developer voice | /dev-voice | Navigation bar | /_pages/voice.md |
| Code of conduct | /code-of-conduct | Navigation bar | /_pages/coc.md |
| Past meetups | /archives | Home page | /_pages/archives.md |
| Speaking at Talk.CSS | /speakers | Past meetups | /_pages/speakers.md |
| Meetup recaps | /XX, where XX is an incremental positive integer starting from 1 | Home page (latest 3), Past meetups | /_posts/YYYY-MM-DD-XX.markdown |


