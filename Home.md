Welcome to the Grazie! wiki!

Grazie! is considered to be in alpha status, but it is usable - I use it for my blog on daviddyess.com.

## About

Grazie! is intended to be a Content Management System. The hope is to design a CMS that can be used on multiple web sites and not have to be maintained as individual code bases. The project is still evolving toward that goal. The earlier versions have been less acceptable to upstream merges, as there hasn't been sufficient separations to cater to upstream and downstream changes. Beginning with v0.7, the Theme and Routing systems will be extensible, so you can maintain a separate code base on a downstream site, in a `/site` folder, and the rest of the code base can stay inline with upstream. 

Thus far, Grazie! has been a Remix 2 code base. In v0.7 it migrates to a React Router 7 code base and the goal, eventually, is to replace the build tools with super speedy Rsbuild. It began supporting SQLite officially and PostgreSQL experimentally. v0.7 drops Postgresql support, hopefully temporarily, until a better adapter system can be built.

## Documentation

The initial documentation will live here and be supplemented with README files in the code base. It's currently a work in progress.
