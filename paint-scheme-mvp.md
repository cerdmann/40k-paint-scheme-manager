# Paint Scheme Tracker MVP Requirements

## Essential Core Requirements

### Basic Scheme Management

- 1.1: Named paint schemes with unique IDs
- 1.2: Faction association
- 1.3: Basic scheme identification

These provide the fundamental paint scheme management capabilities.

### Essential Paint Documentation

- 2.1: Component breakdown (armor, weapons, etc.)
- 2.2: Paint colors for each component
- 2.3: Paint manufacturer tracking

These enable basic paint recipe documentation.

### Core Material Tracking

- 3.1: Basic materials list
- 3.2: Material usage documentation

These provide essential material tracking.

## Requirements Deferred for Future Releases

### Nice-to-Have Features

- Photo attachments (4.2)
- External reference links (4.3)
- Custom fields (6.2)
- Version history (6.1)

### Advanced Features

- Special effects documentation (5.2)
- Integration with model collection (7.1, 7.2)
- Detailed paint sequence tracking (2.4)
- Advanced base design documentation (5.1)

## MVP API Endpoints

Based on the essential requirements, the MVP API should include:

### Paint Schemes

```http
GET /paint-schemes
POST /paint-schemes
GET /paint-schemes/{id}
PATCH /paint-schemes/{id}
```

### Reference Data

```http
GET /reference/paint-manufacturers
GET /reference/component-types
```

## Data Requirements

Essential paint scheme fields for MVP:

- id
- name
- faction
- colors (object with component breakdown)
  - componentName (e.g., armor, weapons)
    - paint name
    - manufacturer
- materials (array of basic material entries)
  - item name
  - use description
- notes (optional text field)

This MVP focuses on the core functionality of documenting paint schemes and their essential components while deferring more complex features like photo management, version history, and advanced integration features to future releases.
