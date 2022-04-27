documentation of setup

# setup github repo
https://github.com/egozen-garage/backpackofwings.com

# init react
`npx create-react-app backpack-of-wings.com`



# init sanity
`npm install --global @sanity/cli && sanity init`

# edit gitignore file
Change `/node_modules` to `node_modules`

# install tailwindcss

https://tailwindcss.com/docs/guides/create-react-app

```
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

# install react router
`npm install react-router-dom`


# add redirects file
go to "public" folder 

add "_redirects" file

add the following line:

`/*  /index.html     200`



# connect with Netlify
go to https://app.netlify.com/
Import Git repository to Netlify
set branch to deploy -> main



# rename Netlify URL
change default name to backpackofwings.com



# sanity cors
go to sanity project > api

go to CORS origins

add new Netlify URL (backpackofwings.netlify.app)


# create beta brench
`git branch beta`

`git checkout beta`





