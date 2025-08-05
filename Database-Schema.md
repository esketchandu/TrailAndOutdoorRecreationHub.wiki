# Database Schema Documentation

## Tables

## users
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | Primary key |
| username | varchar(80) | Unique, not null, indexed |
| email | varchar(120) | Unique, not null, indexed |
| password_hash | varchar(255) | Not null, stores hashed password |
| first_name | varchar(50) | Optional |
| last_name | varchar(50) | Optional |
| bio | text | User biography, optional |
| avatar_url | varchar(500) | S3 URL for profile picture |
| hiking_level | varchar(20) | Default: 'beginner', options: beginner, intermediate, advanced, expert |
| is_active | boolean | Default: true |
| is_admin | boolean | Default: false |
| created_at | timestamp | Default: current timestamp |
| updated_at | timestamp | Default: current timestamp, updates on modification |

## trails
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | Primary key |
| name | varchar(200) | Not null, indexed |
| description | text | Trail description, optional |
| difficulty | varchar(20) | Not null, options: easy, moderate, hard, expert |
| length_km | float | Not null, trail length in kilometers |
| elevation_gain_m | float | Elevation gain in meters, optional |
| geometry | geometry | Not null, PostGIS LINESTRING for trail path |
| region | varchar(100) | Geographic region, optional |
| parking_info | text | Parking details and directions, optional |
| created_by | integer | Foreign key → users.id, not null |
| avg_rating | float | Default: 0.0, calculated from reviews |
| total_reviews | integer | Default: 0, count of reviews |
| created_at | timestamp | Default: current timestamp, indexed |
| updated_at | timestamp | Default: current timestamp, updates on modification |

## reviews
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | Primary key |
| trail_id | integer | Foreign key → trails.id, not null, indexed |
| user_id | integer | Foreign key → users.id, not null, indexed |
| rating | integer | Not null, 1-5 stars |
| title | varchar(200) | Review title, optional |
| content | text | Not null, review text |
| hiked_date | date | Not null, when the trail was hiked |
| weather_condition | varchar(50) | Options: sunny, cloudy, rainy, snowy |
| trail_condition | varchar(50) | Options: excellent, good, muddy, icy, poor |
| crowd_level | varchar(20) | Options: empty, light, moderate, crowded |
| helpful_count | integer | Default: 0, number of helpful votes |
| is_verified_hike | boolean | Default: false, GPS verification |
| created_at | timestamp | Default: current timestamp, indexed |
| updated_at | timestamp | Default: current timestamp, updates on modification |

## points_of_interest
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | Primary key |
| trail_id | integer | Foreign key → trails.id, not null, indexed |
| name | varchar(200) | Not null |
| description | text | POI description, optional |
| type | varchar(50) | Not null, options: viewpoint, waterfall, campsite, water_source, parking, warning, junction |
| location | geometry | Not null, PostGIS POINT |
| latitude | float | Not null, denormalized for quick access |
| longitude | float | Not null, denormalized for quick access |
| elevation_m | float | Elevation in meters, optional |
| distance_from_start_km | float | Distance from trailhead, optional |
| amenities | json | Default: {}, for campsites: {toilets: true, fire_rings: false} |
| seasonal_info | text | Seasonal availability info, optional |
| is_verified | boolean | Default: false |
| created_by | integer | Foreign key → users.id, not null |
| created_at | timestamp | Default: current timestamp |
| updated_at | timestamp | Default: current timestamp, updates on modification |

## photos
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | Primary key |
| uuid | uuid | Unique, default: generated UUID, for S3 keys |
| trail_id | integer | Foreign key → trails.id, not null, indexed |
| user_id | integer | Foreign key → users.id, not null |
| poi_id | integer | Foreign key → points_of_interest.id, optional |
| original_url | varchar(500) | Not null, S3 URL for original image |
| thumbnail_url | varchar(500) | S3 URL for thumbnail version |
| medium_url | varchar(500) | S3 URL for medium version |
| caption | text | Photo caption, optional |
| latitude | float | GPS latitude from EXIF or manual |
| longitude | float | GPS longitude from EXIF or manual |
| location_on_trail | geometry | PostGIS POINT, optional |
| taken_at | timestamp | When photo was taken, from EXIF |
| camera_make | varchar(100) | Camera manufacturer from EXIF |
| camera_model | varchar(100) | Camera model from EXIF |
| likes_count | integer | Default: 0 |
| is_featured | boolean | Default: false, admin can feature |
| uploaded_at | timestamp | Default: current timestamp, indexed |

## hazards
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | Primary key |
| trail_id | integer | Foreign key → trails.id, not null, indexed |
| reported_by | integer | Foreign key → users.id, not null |
| type | varchar(50) | Not null, options: fallen_tree, flooding, wildlife, ice, rockfall, trail_damage, closure |
| severity | varchar(20) | Not null, options: low, medium, high, extreme |
| title | varchar(200) | Not null |
| description | text | Not null, detailed hazard description |
| location | geometry | Not null, PostGIS POINT |
| latitude | float | Not null, denormalized for quick access |
| longitude | float | Not null, denormalized for quick access |
| status | varchar(20) | Default: 'active', options: active, monitoring, resolved |
| resolved_at | timestamp | When hazard was resolved |
| resolved_by | integer | Foreign key → users.id, optional |
| resolution_notes | text | Notes about resolution, optional |
| expires_at | timestamp | Auto-expiration date, optional |
| verified_by_admin | boolean | Default: false |
| reported_at | timestamp | Default: current timestamp, indexed |
| updated_at | timestamp | Default: current timestamp, updates on modification |

## trip_plans
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | Primary key |
| trail_id | integer | Foreign key → trails.id, not null |
| organizer_id | integer | Foreign key → users.id, not null |
| title | varchar(200) | Not null |
| description | text | Trip description, optional |
| planned_date | date | Not null, indexed |
| start_time | time | Not null |
| estimated_end_time | time | Optional |
| meeting_point | varchar(200) | Meeting location description |
| meeting_point_location | geometry | PostGIS POINT, optional |
| meeting_lat | float | Meeting point latitude |
| meeting_lon | float | Meeting point longitude |
| max_participants | integer | Default: 10 |
| difficulty_level | varchar(20) | Should match trail difficulty |
| pace | varchar(20) | Options: leisurely, moderate, fast |
| requirements | json | Default: [], array of required items |
| notes | text | Additional notes, optional |
| status | varchar(20) | Default: 'active', options: active, cancelled, completed |
| is_public | boolean | Default: true |
| created_at | timestamp | Default: current timestamp |
| updated_at | timestamp | Default: current timestamp, updates on modification |

## Junction Tables

## trip_participants
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| trip_plan_id | integer | Primary key, foreign key → trip_plans.id |
| user_id | integer | Primary key, foreign key → users.id |
| status | varchar(20) | Default: 'pending', options: pending, confirmed, declined |
| joined_at | timestamp | Default: current timestamp |

## favorite_trails
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| user_id | integer | Primary key, foreign key → users.id |
| trail_id | integer | Primary key, foreign key → trails.id |
| favorited_at | timestamp | Default: current timestamp |

## hazard_photos
| Column Name | Data Type | Details |
|-------------|-----------|---------|
| hazard_id | integer | Primary key, foreign key → hazards.id |
| photo_id | integer | Primary key, foreign key → photos.id |

## Database Constraints

### Unique Constraints
- `users.username` - Each username must be unique
- `users.email` - Each email must be unique
- `photos.uuid` - Each photo UUID must be unique
- `(reviews.trail_id, reviews.user_id)` - One review per user per trail

### Foreign Key Constraints
- All foreign keys enforce referential integrity
- Cascade delete is enabled for reviews, photos, POIs, and hazards when a trail is deleted
- User deletion is restricted if they have associated content

### Check Constraints (enforced in application)
- `reviews.rating` must be between 1 and 5
- `hazards.severity` must be one of: low, medium, high, extreme
- `trails.difficulty` must be one of: easy, moderate, hard, expert

### Indexes for Performance
- `users.username` - For login queries
- `users.email` - For login queries
- `trails.name` - For search functionality
- `trails.created_at` - For sorting newest trails
- `reviews.trail_id` - For fetching trail reviews
- `reviews.user_id` - For user review history
- `reviews.created_at` - For sorting reviews
- `photos.trail_id` - For trail photo galleries
- `photos.uploaded_at` - For recent photos
- `hazards.trail_id` - For active hazards on trail
- `hazards.reported_at` - For recent hazards
- `points_of_interest.trail_id` - For trail POIs
- `trip_plans.planned_date` - For upcoming trips

### Spatial Indexes (automatically created by PostGIS)
- `trails.geometry` - For spatial queries
- `points_of_interest.location` - For nearby POIs
- `photos.location_on_trail` - For photo locations
- `hazards.location` - For hazard proximity
- `trip_plans.meeting_point_location` - For meeting point searches
