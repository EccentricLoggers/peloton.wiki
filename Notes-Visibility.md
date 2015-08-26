|                                  |                                                        |         |                   |          |          |                                    |
|----------------------------------|--------------------------------------------------------|---------|-------------------|----------|----------|------------------------------------|
|                                  | **vtid**                                                   | **vbeg**    | **vend**              | **visible?** | **mutable?** | **Constraint**                         |
| **Past Insert/Past Delete**          | INITIAL                                                | <= lcid | < lcid            | N        | N        |                                    |
| **Past Insert/Future Delete**        | INITIAL                                                | <= lcid | > lcid and <> INF | Y        | N        |                                    |
| **Past Insert/Alive**                | INITIAL                                                | <= lcid | INF               | Y        | Y        |                                    |
| **Future Insert/Futre Delete**      | INITIAL                                                | > lcid  | > lcid and <> INF | N        | N        |                                    |
| **Future Insert/Alive**              | INITIAL                                                | > lcid  | INF               | N        | N        | May conflict Insert key constraint |
| **Aborted Insert**                   | INVALID                                                | INF     | INF               | N        | N        |                                    |
| **Deleted own Insert**               | INVALID                                                | INF     | <> INF            | N        | N        |                                    |
| **Impossible**                       | tid                                                    | <= lcid | < lcid            |          |          |                                    |
| **Impossible**                       | tid                                                    | <= lcid | > lcid and <> INF |          |          |                                    |
| **Own Latched for Delete**           | tid                                                    | <= lcid | INF               | N        | N        |                                    |
| **Impossible**                       | tid                                                    | > lcid  | > lcid and <> INF |          |          |                                    |
| **Impossible**                       | tid                                                    | > lcid  | INF               |          |          |                                    |
| **Own Dirty Insert**                 | tid                                                    | INF     | INF               | Y        | Y        |                                    |
| **Past Insert/Other dirty delete**   | <> tid and <> INF                                      | <= lcid | INF               | Y        | N        |                                    |
| **Future Insert/Other dirty delete** | <> tid and <> INF                                      | > lcid  | INF               | N        | N        |                                    |
| **Other dirty Insert**               | <> tid and <> INF                                      | INF     | INF               | N        | N        |                                    |
|                                  |                                                        |         |                   |          |          |                                    |
|                                  |                                                        |         |                   |          |          |                                    |
|                                  |                                                        |         |                   |          |          |                                    |
|                                  |                                                        |         |                   |          |          |                                    |
| Rule 0:                          | Visible = the tuple should be present in a SELECT      |         |                   |          |          |                                    |
| Rule 1:                          | Only try to latch a tuple's vtid when it's visible     |         |                   |          |          |                                    |
| Rule 2:                          | vbeg and vend are changed only in the committing phase |         |                   |          |          |                                    |
| Rule 3:                          | Only visible tuples are mutable (but not vice versa)   |         |                   |          |          |                                    |

Extended from : http://imdm.ws/2014/papers/schwalb.pdf :+1: 