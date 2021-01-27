# Services

1. Auth
2. Email
3. Car Exploration
4. Car Dealer
5. Car Purchase

## API Overview

```
Auth:
  - auth0/
    - middlewares/
      - index
    - controllers/
      - index
  - admin/
    - middlewares/
      - index
      - request-validators
    - controllers/
      - index
  - user/
    - middlewares/
      - index
      - request-validators
    - controllers/
      - index
  - dealer/
    - middlewares/
      - index
      - request-validators
    - controllers/
      - index
  - router

Email:
  - middlewares/
      - index
  - controllers/
    - index
  - router

CarExploration:
  - search/
    - middlewares/
      - index
    - controllers/
      - index
  - get-car/
    - controllers
      - index
      - get-all-brands
      - get-all-brand-models
      - get-all-model-cars
      - add-to-favourites
  - router

CarDealer:
    - add-car/
      - middlewares/
        - index
      - controllers/
        - index
    - get-cars/
      - middlewares/
        - index
      - controllers/
        - index
        - get-a-car
        - get-all-cars
    - update-a-car/
      - middlewares/
        - index
      - controllers/
        - index
    - remove-a-car/
      - middlewares/
        - index
      - controllers/
        - index
    - archive-a-car/
      - middlewares/
        - index
      - controllers/
        - index
    - router

Analytics:
  - middlewares/
      - index
  - controllers/
    - index
  - router
```

## 1. Auth

Provides services for authentication and authorization, including:
1. Sign up
2. Login
3. Refresh Access
4. Logout
5. Change Password
6. Reset Password

The auth management involved here are:
- Passport/Auth0: Consists of Basic Auth, Google OAuth2, and Facebook Auth.
- Conventional: These are custom auth services without 3rd-party auth support.

## 2. Email

Provides preconfigured emailing service for internal and external use.

## 3. Car Exploration

This provides services for car discovery, exploration and research.

- Search
- Get all car brands/makes
- Get all models of a car brand/make
- Get all cars of a car model
- Get all body styles
- Get all cars of a body style
- Get all cars within a price range
- Get all lifestyles
- Get all cars befitting a lifestyle
- Get a car
- Add car to favourites
- Get car favourites
- Remove car from favourites
- Get suggestions to car favourites
- Get best deals

## 4. Car Dealer

This provides services for a car dealer to setup and manage shop online.

- Get all cars
- Add a car
- Get a car
- Update a car
- Remove a car
- Archive a car

## 5. Car Purchase

This service facilitates all that is involved in buying-and-selling of cars including:

- Placing order
- Payment
- Tracking
- Review
- Feedback

…and so on.

## 6. Analytics

This provides the service for receiving, processing, storing, and display of the system analysis of the app, altogether.

With this data, especially when displayed on a chart on the client side, can be used to make better business and technical decisions, moving forward.