# SocialMedia


## Fields

| Field                                                             | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `alt`                                                             | *?string*                                                         | :heavy_minus_sign:                                                | Accessibility caption / alt text                                  |
| `height`                                                          | *?float*                                                          | :heavy_minus_sign:                                                | Media height in pixels                                            |
| `id`                                                              | *?string*                                                         | :heavy_minus_sign:                                                | Provider media id, when the media is individually addressable     |
| `position`                                                        | *?float*                                                          | :heavy_minus_sign:                                                | Ordering of the media within the post; 1 is the first             |
| `thumbnailUrl`                                                    | *?string*                                                         | :heavy_minus_sign:                                                | Thumbnail or cover image URL for video media                      |
| `type`                                                            | [?Shared\SocialMediaType](../../Models/Shared/SocialMediaType.md) | :heavy_minus_sign:                                                | Type of media                                                     |
| `url`                                                             | *string*                                                          | :heavy_check_mark:                                                | URL of the media asset                                            |
| `width`                                                           | *?float*                                                          | :heavy_minus_sign:                                                | Media width in pixels                                             |