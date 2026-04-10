'''mermaid
flowchart TD
    A([Start]) --> B[Open the Application]
    B --> C[Login or Create an Account]
    C --> D[Browse Products]
    D --> E[Select a Product]
    E --> F[Add Product to Cart]
    F --> G[Review Order Details]
    G --> H[Choose a Payment Method]
    H --> I[Confirm Your Order]
    I --> J{Was the Order Successful?}
    J -- No -->K[Try Again]
    J -- Yes -->L[Order Successfully Placed]
    L --> M[Order is Processed By Vendor]
    M --> N[Product is Delivered}
    N --> O([End])
'''
