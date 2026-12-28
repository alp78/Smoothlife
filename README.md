# Smoothlife

A web application for a smoothie bar. Customers compose a smoothie from the available ingredients, see its weight, calories and price, and place their order. It is written in JavaScript with Meteor and MongoDB.

## Pages

**For customers**

- `/menu`: smoothies prepared by the team
- `/make`: a smoothie to compose from one green vegetable, two fruits and one seed
- `/orders`: orders of the signed-in customer

**For the team**

- `/ingredient`: new ingredient, with its type, weight, calories and price in Swiss francs
- `/smoothies`: new smoothie for the menu

## Code structure

- `collections/`: ingredients, menu and orders, with the validation of their fields
- `smoothies/`: customer pages
- `admin/`: team pages
- `lib/routes.js`: addresses of the pages
- `server/server.js`: data sent to the browser

The comments in the code are in French.

## Installation

The application needs [Meteor](https://www.meteor.com/). It was written for version 1.3.2.4, which Meteor downloads at the first start.

```bash
git clone https://github.com/alp78/Smoothlife
cd Smoothlife
meteor
```

Open <http://localhost:3000>.

## Security

This is a prototype. It keeps the Meteor package `insecure`, so any visitor can change the data, and the team pages have no access control. Remove the package and add access rules before you publish the application.
