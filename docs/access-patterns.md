# LifeTrail access patterns

## Create-a-project rules
- Title: required, 1-50 characters. Duplicate titles are allowed.
- Description: required, up to 1,000 characters.
- Categories: optional, up to 5 free-text tags of up to 30 characters, stored lowercase.
- Status: always starts `active`. No target date in this version.
- Post and comment text: up to 2,000 characters. Posts may have one photo (Phase 4).

## Projects (Phase 2)
| ID | Question the app asks | Type | Inputs | Returns | Sort, filters, rules |
|---|---|---|---|---|---|
| AP1 | Get one project | Read | projectId | One project | Not found if soft-deleted |
| AP2 | Create a project | Write | ownerId, title, description, categories | The new project | Starts `active` |
| AP3 | Edit a project | Write | projectId, changed fields | The updated project | Owner only |
| AP4 | List my projects | Read | ownerId | Projects | Newest first, pages of 25, hide deleted |
| AP5 | Browse recent projects | Read | none | Projects from everyone | Newest first, pages of 25, hide deleted |
| AP6 | Soft-delete a project | Write | projectId | Nothing | Owner only; sets `deleted` |

## Posts (Phase 2)
| ID | Question the app asks | Type | Inputs | Returns | Sort, filters, rules |
|---|---|---|---|---|---|
| AP8 | Create a post | Write | projectId, text, photo (Phase 4) | The new post | Owner only; project must exist and not be deleted |
| AP9 | View one post with its first comments | Read | projectId, postId | One post + up to 25 comments | Comments oldest first |
| AP10 | List a project's posts | Read | projectId | Posts | Newest first, pages of 25 |
| AP11 | Edit a post | Write | postId, text | The updated post | Owner only; sets `editedAt` |
| AP12 | Delete a post | Write | postId | Nothing | Owner only |

## Comments (Phase 3)
| ID | Question the app asks | Type | Inputs | Returns | Sort, filters, rules |
|---|---|---|---|---|---|
| AP13 | Add a comment | Write | postId, authorId, text, type | The new comment | Anyone logged in; adds 1 to the post's comment count; notifies the owner if the author isn't the owner |
| AP14 | List a post's comments | Read | postId | Comments | Oldest first, pages of 25 |
| AP15 | Edit a comment | Write | commentId, text | The updated comment | Author only; sets `editedAt` |
| AP16 | Delete a comment | Write | commentId | Nothing | Author only; subtracts 1 from the count |

## Likes (Phase 3)
| ID | Question the app asks | Type | Inputs | Returns | Sort, filters, rules |
|---|---|---|---|---|---|
| AP17 | Like a post | Write | postId, userId | Nothing | Fails if already liked; adds 1 to the like count |
| AP18 | Unlike a post | Write | postId, userId | Nothing | Fails if not liked; subtracts 1 |
| AP19 | Has this user liked this post? | Read | postId, userId | Yes or no | One exact item lookup |

Like and comment counts are stored on the post item, so AP9 and AP10 return them for free.
AP7 (title versioning) was dropped on 3 December 2026; duplicate titles are allowed.