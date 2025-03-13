# 1st Functionality: Search TCG Cards by keyword

On the index page of the TCG Cards, there will be a search bar where users can enter a keyword. When the user submits their query, the application should return all cards that contain the specified keyword in their name.

Index with no query:
![Screenshot_2025-03-13-16-39-55_1920x1080](https://github.com/user-attachments/assets/4223355b-916a-4be9-bddb-060a579fc150)

Index with query `keyword = 'gar'`
![Screenshot_2025-03-13-16-40-18_1920x1080](https://github.com/user-attachments/assets/d4a3a27d-4732-41e5-b885-3a5c65e2c700)

Functionality code:
```php
if ($request->has('keyword') && ! empty($request->keyword)) {
    $query->where('name', 'like', '%'.$request->keyword.'%');
}
```

# 2nd Functionality: Filter TCG Cards by price (Up / Down)

On the index page of the TCG Cards, there will be a selection box allowing users to choose a filter: "Price: Low to High" or "Price: High to Low." When the user submits their selection, the application will return all the cards filtered by the price attribute.

Index with no option:
![Screenshot_2025-03-13-16-39-55_1920x1080](https://github.com/user-attachments/assets/4223355b-916a-4be9-bddb-060a579fc150)

Index with query `sort='price_asc'` (Low to High)
![Screenshot_2025-03-13-16-53-07_1920x1080](https://github.com/user-attachments/assets/d3fc7d8e-0992-4e99-8762-2970c57206d6)

Index with query `sort='price-desc'` (High to Low)
![Screenshot_2025-03-13-16-58-39_1920x1080](https://github.com/user-attachments/assets/debec82e-493f-44ab-af29-b77b1b1b4c47)'

Functionality code:
```php
if ($request->has('sort')) {
    switch ($request->sort) {
        case 'price_asc':
            $query->orderBy('price', 'asc');
            break;
        case 'price_desc':
            $query->orderBy('price', 'desc');
            break;
    }
}
```
# 3rd Functionality: Filter TCG Cards by PSA (Up / Down)

On the index page of the TCG Cards, there will be a selection box allowing users to choose a filter: "PSA: Highest First" or "PSA: Lowest First". When the user submits their selection, the application will return all the cards filtered by the PSA attribute.

Index with no option:
![Screenshot_2025-03-13-16-39-55_1920x1080](https://github.com/user-attachments/assets/4223355b-916a-4be9-bddb-060a579fc150)

Index with query `sort='psa_asc'` (Lowest First)
![Screenshot_2025-03-13-17-04-45_1920x1080](https://github.com/user-attachments/assets/3ecd2146-0aa9-4a02-91ac-d9c52e1e3b62)

Index with query `sort='psa_desc'` (Highest First)
![Screenshot_2025-03-13-17-05-30_1920x1080](https://github.com/user-attachments/assets/4d881ae3-b1ee-41e2-9c75-3626763fefdd)

Functionality code:
```php
if ($request->has('sort')) {
    switch ($request->sort) {
        case 'psa_desc':
            $query->orderByRaw("CASE
                WHEN PSAgrade = 'undefined' THEN 0
                ELSE CAST(PSAgrade AS UNSIGNED)
                END DESC");
            break;
        case 'psa_asc':
            $query->orderByRaw("CASE
                WHEN PSAgrade = 'undefined' THEN 0
                ELSE CAST(PSAgrade AS UNSIGNED)
                END ASC");
            break;
    }
}
```

# 4th Functionality: Filter TCG Cards by creation date (Up / Down)
On the index page of the TCG Cards, there will be a selection box allowing users to choose a filter: "Newest First" or "Oldest First". When the user submits their selection, the application will return all the cards filtered by the creation date attribute.

Index with no option:
![Screenshot_2025-03-13-16-39-55_1920x1080](https://github.com/user-attachments/assets/4223355b-916a-4be9-bddb-060a579fc150)

Index with query `sort='newest'` (Newest First)
![Screenshot_2025-03-13-17-13-23_1920x1080](https://github.com/user-attachments/assets/60cfcbff-9e54-42e1-b457-15af09f636cf)

Index with query `sort='oldest'` (Oldest First)
![Screenshot_2025-03-13-17-14-24_1920x1080](https://github.com/user-attachments/assets/3550bed5-6a1a-4ae6-9c46-03a0847225ce)

Functionality code:
```php
if ($request->has('sort')) {
    switch ($request->sort) {
        case 'newest':
            $query->orderBy('created_at', 'desc');
            break;
        case 'oldest':
            $query->orderBy('created_at', 'asc');
            break;
    }
}
```