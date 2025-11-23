# Flutter Dynamic Routes Catalog

A Flutter application demonstrating advanced routing patterns including static routes, dynamic routes with parameters, multi-segment route parsing, and unknown route handling.

## Features

- Static route definitions
- Dynamic route parsing with parameters (`/product/:id`)
- Multi-segment route parsing (`/category/:slug/product/:id`)
- Route arguments passing
- Return values from routes
- Unknown route handling (404 page)
- Product catalog with detail pages
- SnackBar notifications for route return values

## Getting Started

### Prerequisites

- Flutter SDK (3.9.2 or higher)
- Dart SDK
- Android Studio / VS Code with Flutter extensions (optional but recommended)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd flutter_dynamic_routes_catalog
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the application**
   ```bash
   flutter run
   ```

   Or run on a specific device:
   ```bash
   flutter run -d chrome        # Web
   flutter run -d android       # Android
   flutter run -d ios           # iOS
   flutter run -d windows       # Windows
   ```

### Development Commands

```bash
# Check for issues
flutter analyze

# Run tests
flutter test

# Build for production
flutter build apk          # Android
flutter build ios          # iOS
flutter build web          # Web
flutter build windows      # Windows
```

## Route List

### Static Routes

| Route | Description | Widget |
|-------|-------------|--------|
| `/` | Home page | `MyHomePage` |
| `/detail` | Product detail page (requires arguments) | `ProductDetailPage` |

### Dynamic Routes

| Route Pattern | Description | Parameters |
|---------------|-------------|------------|
| `/product/:id` | Product detail by ID | `id` (integer) |
| `/category/:slug/product/:id` | Product detail with category | `slug` (string), `id` (integer) |

### Route Handling Flow

1. **Static Routes** → Checked first in `routes` map
2. **Dynamic Routes** → Parsed in `onGenerateRoute`
3. **Unknown Routes** → Handled by `onUnknownRoute` → Shows `NotFoundPage`

## Example URLs and Arguments

### Valid Routes with Examples

#### Static Routes

```dart
// Home page (no arguments)
Navigator.pushNamed(context, '/');

// Product detail with arguments (Map)
Navigator.pushNamed(
  context, 
  '/detail', 
  arguments: {
    'id': 1,
    'name': 'Laptop',
    'price': 1299.99,
    'description': 'Yüksek performanslı dizüstü bilgisayar'
  }
);
```

#### Dynamic Routes - Simple Product

```dart
// Product by ID (ID extracted from route)
Navigator.pushNamed(context, '/product/1');  // Shows product with ID 1
Navigator.pushNamed(context, '/product/2');  // Shows product with ID 2
Navigator.pushNamed(context, '/product/5');  // Shows product with ID 5
```

#### Dynamic Routes - Category + Product

```dart
// Category slug and product ID extracted from route
Navigator.pushNamed(context, '/category/electronics/product/1');
// → categorySlug: 'electronics', productId: 1

Navigator.pushNamed(context, '/category/computer/product/2');
// → categorySlug: 'computer', productId: 2

Navigator.pushNamed(context, '/category/accessories/product/3');
// → categorySlug: 'accessories', productId: 3
```

### Invalid Routes (Will show 404 - NotFoundPage)

```dart
// Unknown routes trigger onUnknownRoute
Navigator.pushNamed(context, '/unknown');
Navigator.pushNamed(context, '/taninmayan-rota-404');
Navigator.pushNamed(context, '/product/invalid');  // Invalid ID (not integer)
Navigator.pushNamed(context, '/category/electronics/product/999');  // Product not found
Navigator.pushNamed(context, '/xyz/abc');
```

### Testing 404 Page

The app includes test buttons to demonstrate the 404 page:
- On **MyHomePage**: Orange "404 Sayfasını Test Et" button
- On **HomePage**: Orange "404 Sayfasını Test Et (onUnknownRoute)" button

Click these buttons to see the `NotFoundPage` with:
- 404 error display
- Attempted route name
- "Ana Sayfaya Dön" (Return to Home) button

## Architecture Notes

### Approach and Design Decisions

This project demonstrates a **three-tier routing system** that handles:
1. **Static routes** for common pages (fast lookup)
2. **Dynamic routes** with parameter parsing (flexible URLs)
3. **Unknown routes** with graceful error handling (404 pages)

The approach prioritizes:
- **Type safety** with null-safe operators and type checking
- **Error handling** with fallbacks for invalid routes
- **Extensibility** for adding new route patterns
- **User experience** with informative error pages

### Route Configuration

The application uses a three-tier routing system:

1. **Static Routes (`routes`)**
   - Defined in `MaterialApp.routes`
   - Fast lookup for common routes
   - Example: `/`, `/detail`

2. **Dynamic Routes (`onGenerateRoute`)**
   - Handles parameterized routes
   - Parses route segments
   - Extracts parameters (ID, slug, etc.)
   - Validates and processes route data
   - Returns `MaterialPageRoute` or `null`

3. **Unknown Routes (`onUnknownRoute`)**
   - Fallback for unmatched routes
   - Shows `NotFoundPage` with error information
   - Provides navigation back to home

### Route Parsing Logic

```dart
// Route segments are split and analyzed
final segments = routeName.split('/').where((s) => s.isNotEmpty).toList();

// Pattern matching for multi-segment routes
if (segments.length == 4 && 
    segments[0] == 'category' && 
    segments[2] == 'product') {
  // Extract: categorySlug = segments[1]
  // Extract: productId = segments[3]
}
```

### Arguments Passing

#### Passing Arguments to Route

```dart
// Example: Passing product data to /detail route
Navigator.pushNamed(
  context, 
  '/detail', 
  arguments: {
    'id': 1,
    'name': 'Laptop',
    'price': 1299.99,
    'description': 'Yüksek performanslı dizüstü bilgisayar'
  }
);

// Arguments are automatically passed for dynamic routes
// /product/1 → product with ID 1 is found and passed as arguments
// /category/electronics/product/2 → product with ID 2 + categorySlug are passed
```

#### Receiving Arguments from Route

```dart
// In ProductDetailPage or any route widget
final arguments = ModalRoute.of(context)?.settings.arguments;

// Safe type checking
if (arguments is Map<String, dynamic>) {
  final product = arguments;
  final productId = product['id'];
  final productName = product['name'];
  final categorySlug = product['categorySlug']; // For category routes
}
```

#### Returning Values from Route

```dart
// In ProductDetailPage - Return value when navigating back
Navigator.pop(context, 'sepeteEklendi');
// or
Navigator.pop(context, {'status': 'success', 'message': 'Product added'});

// In HomePage - Receive return value
final result = await Navigator.pushNamed(
  context, 
  '/detail',
  arguments: product
);

if (result != null && context.mounted) {
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(
      content: Text('$result'),
      duration: const Duration(seconds: 2),
    ),
  );
}
```

### Key Components

#### MyApp
- Root widget containing route configuration
- Static `products` list for demo data
- Route generation logic
- Unknown route handling

#### HomePage
- Displays product catalog
- Navigates to product details
- Handles return values from routes
- Shows SnackBar notifications

#### ProductDetailPage
- Receives product data via route arguments
- Displays product information
- Returns value when navigating back
- Handles missing arguments gracefully

#### NotFoundPage
- 404 error page
- Shows attempted route name
- Provides navigation back to home
- User-friendly error messaging

### Best Practices Implemented

1. **Null Safety**: All route arguments are checked before use
2. **Type Safety**: Type checking with `is` operator before casting
3. **Error Handling**: Graceful fallbacks for invalid routes
4. **Context Safety**: `context.mounted` checks before using context
5. **Separation of Concerns**: Route logic separated from UI components
6. **Extensibility**: Easy to add new route patterns

### Extending the Routing System

To add a new route pattern:

1. **Add to `onGenerateRoute`:**
   ```dart
   // Example: /user/:id/profile
   if (segments.length == 3 && 
       segments[0] == 'user' && 
       segments[2] == 'profile') {
     final userId = int.tryParse(segments[1]);
     // Handle route
   }
   ```

2. **Create corresponding page widget**

3. **Update route documentation**

## Project Structure

```
lib/
  └── main.dart          # Main application file with all routes and pages
```

## Sample Product Data

The app includes 5 sample products:
- ID: 1 - Laptop (₺1299.99)
- ID: 2 - Mouse (₺29.99)
- ID: 3 - Keyboard (₺79.99)
- ID: 4 - Monitor (₺349.99)
- ID: 5 - Headphones (₺149.99)

## Testing Routes

You can test routes programmatically or via deep links:

```dart
// Test in code
Navigator.pushNamed(context, '/product/1');

// Deep link (if configured)
// app://product/1
// app://category/electronics/product/2
```

## Troubleshooting

### Route not found
- Check route name spelling
- Verify route is defined in `routes` or `onGenerateRoute`
- Ensure parameters match expected types

### Arguments not received
- Verify arguments are passed: `arguments: data`
- Check type in receiving page: `arguments is Map<String, dynamic>`
- Use null-safe operators: `ModalRoute.of(context)?.settings.arguments`

### Return value not received
- Ensure `await` is used: `await Navigator.pushNamed(...)`
- Check return value in `Navigator.pop(context, value)`
- Verify context is still mounted: `context.mounted`

## License

This project is a demonstration application for educational purposes.

## Contributing

This is a learning project. Feel free to fork and experiment with different routing patterns!
