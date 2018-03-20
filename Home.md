# Capstone Wiki

The current build of develop branch is running [here](https://capstone-dev.netlify.com). The current commit history is [here](https://github.com/joshua-scott/capstone/commits/develop).

## Tasks

### Contributing

- To get a new task: simply put your name in the 'People' column, to tell everyone which feature you're working on. Then when you've finished:
  - push your local branch to remote
  - submit a Pull Request to `develop` branch at [github](https://github.com/joshua-scott/capstone)

### Task list

| Task                                                                                                                                                                                                                                                          | People                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Make a list of products display reliably after selecting a subcategory (current issues are: language changing doesn't really work here, as subcategories don't know their own translations... also there aren't many products there yet so it's hard to test) | `Josh` to develop it, `Satumaarit` and `Lauri` to add products etc to Prismic |
| Style ProductListView and ProductSimple components. They're the ones that (should) show after clicking a subcategory. Btw, you can also check out the Netlify forms link near the bottom of this post. You could put that into the ProductDetail too.         | `Mala` and `Lmita`                                                            |
| R & D page needs styling, and to get its data from Prismic (both languages)                                                                                                                                                                                   | `Ilja`                                                                        |
| About page also needs styling, and to get its data from Prismic (both languages)                                                                                                                                                                              | `Robin Jacobs`                                                                |
| Finish styling categories and subcategories views. I think the colour is cool but a bit 'too much' for the site. Also, should the subcategories only show on click? I think they might look better if they're already displayed on page load.                 | `Khoi` and `Brian`? Or another task from `other tasks` section                |
| Cat/subcat icons and styling. Once that's done, perhaps you could ask Satumaarit about moving some of the Excel data into prismic?                                                                                                                            | `Xuan Lan Nguyen`                                                             |
| Go through the [Frontend checklist](https://github.com/thedaviddias/Front-End-Checklist) and fix some of the stuff we're missing (i.e. most things). Some of it isn't very important, but some of it really is...                                             |                                                                               |
| Much of the metadata stuff above is probably best done using this [Vue plugin](https://github.com/declandewet/vue-meta)                                                                                                                                       |                                                                               |
| Google analytics                                                                                                                                                                                                                                              |                                                                               |
| Forms so customers can enquire about products (and potentially get website feedback too?).                                                                                                                                                                    |                                                                               |
| This should be easily achieved using [Netlify Forms](https://www.netlify.com/docs/form-handling/), which just got out of Beta today! (20.3)                                                                                                                   |                                                                               |
| Consider implementing something like [Prerender SPA Plugin](https://github.com/chrisvfritz/prerender-spa-plugin), to improve SEO                                                                                                                              |                                                                               |
| *Add other tasks that come up here*                                                                                                                                                                                                                           |                                                                               |