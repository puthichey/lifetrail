# LifeTrail database design

One DynamoDB table, `lifetrail-table`, on-demand billing, with string keys `PK` and `SK`
and two global secondary indexes. Every access pattern is a GetItem or Query; nothing scans.

## IDs
Project, post and comment IDs are the creation time followed by a short random part,
for example `2026-12-03T19:59:12.345Z_a1b2c3d4`, built from `new Date().toISOString()`
and part of `crypto.randomUUID()`. This makes a sort key time-ordered, buildable from the
URL alone, and collision-free. The IDs reveal creation time, which is public anyway.

## Item types
| Item | PK | SK | GSI1PK / GSI1SK | GSI2PK / GSI2SK | Other attributes |
|---|---|---|---|---|---|
| Project | `PROJECT#<projectId>` | `METADATA` | `USER#<ownerId>` / `PROJECT#<projectId>` | `PROJECTS` / `PROJECT#<projectId>` | title, description, categories (string set), status, ownerId, createdAt, editedAt, deleted |
| Post | `PROJECT#<projectId>` | `POST#<postId>` | | | text, createdAt, editedAt, likeCount, commentCount, photo (Phase 4) |
| Comment | `POST#<postId>` | `COMMENT#<commentId>` | | | authorId, text, type (advice or motivation), createdAt, editedAt |
| Like | `POST#<postId>` | `LIKE#<userId>` | | | createdAt |

## Indexes
| Index | Partition key | Sort key | Serves | Projection |
|---|---|---|---|---|
| GSI1 | `GSI1PK` (`USER#<ownerId>`) | `GSI1SK` | AP4 list my projects | All attributes |
| GSI2 | `GSI2PK` (`PROJECTS`) | `GSI2SK` | AP5 browse recent | All attributes |

## Access patterns to operations
| Pattern | Operation | Key |
|---|---|---|
| AP1 get project | GetItem | `PROJECT#<id>` / `METADATA`; 404 if `deleted` |
| AP2 create project | PutItem, `attribute_not_exists(PK)` | as above, with GSI1 and GSI2 attributes set |
| AP3 edit project | UpdateItem | as above |
| AP4 my projects | Query GSI1, newest first | `GSI1PK = USER#<ownerId>` |
| AP5 browse recent | Query GSI2, newest first | `GSI2PK = PROJECTS` |
| AP6 soft delete | UpdateItem | set `deleted = true`, remove all GSI attributes |
| AP8 create post | PutItem, `attribute_not_exists(PK)` | `PROJECT#<id>` / `POST#<postId>` |
| AP9 view post | GetItem, then Query comments | post key; then `POST#<postId>`, `begins_with COMMENT#` |
| AP10 list posts | Query, newest first | `PROJECT#<id>`, `begins_with POST#` |
| AP11 edit post | UpdateItem | `PROJECT#<id>` / `POST#<postId>` |
| AP12 delete post | DeleteItem, then clean up the post's partition | see "Deleting a post" |
| AP13 add comment | Transaction: Put comment + ADD 1 to post's `commentCount` | `POST#<postId>` / `COMMENT#<commentId>` |
| AP14 list comments | Query, oldest first | `POST#<postId>`, `begins_with COMMENT#` |
| AP15, AP16 edit, delete comment | UpdateItem, DeleteItem (+ count in a transaction) | `POST#<postId>` / `COMMENT#<commentId>` |
| AP17, AP18 like, unlike | Transaction: Put or Delete like (conditional) + ADD ±1 to `likeCount` | `POST#<postId>` / `LIKE#<userId>` |
| AP19 liked? | GetItem | `POST#<postId>` / `LIKE#<userId>` |

## Soft delete: sparse indexes
An item without an index's key attributes is not in that index. Soft-deleting a project sets
`deleted = true` and removes GSI1PK, GSI1SK, GSI2PK and GSI2SK, so it disappears from AP4 and
AP5 with no filtering or scanning. A direct GetItem still finds it, so the service returns 404.

## Deleting a post
A post's comments and likes live in its own partition, `POST#<postId>`. Deleting a post deletes
the post item, then queries that partition and batch-deletes the comments and likes, so nothing
is left orphaned.

## Trade-offs accepted
- GSI2 puts every project in one index partition. Fine at LifeTrail's scale; at large scale it
  becomes a hot partition, fixed by splitting it by month (`PROJECTS#2026-12`).
- Indexes are eventually consistent: a new project can take up to a second to appear in lists.
- Viewing a post is two requests (the post, then its comments), run in parallel.
- No ad-hoc queries or text search; browsing by category is out of scope.

## Alternatives rejected
- One table per entity: DynamoDB has no joins, so the project page would need several requests.
- PostgreSQL: the data is relational in shape, but it bills by the hour, needs a VPC and
  connection pooling with Lambda, and the course outcome requires DynamoDB.
- Title auto-versioning: needed a counter item per title; dropped to reduce complexity.