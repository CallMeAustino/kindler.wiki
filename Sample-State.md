```
{
    entities: {
              projects: {
                  1: {
                     id: 1,
                     name: 'Momopoly: Monopoly for Moms!',
                     description: 'Realize the working class dream!',
                     category: 'Games',
                     author_id: 1,
                     backer_ids: [2,3,6,7,13],
                     comment_ids: [1,3,5,7,9]
                  },
                  2: {
                     id: 2,
                     name: 'Beethoven, a Story about My Dog',
                     description: 'Please help me realize my dream of making a movie about my dog.',
                     category: 'film',
                     author_id: 2,
                     backer_ids: [1,3,4,5,6],
                     comment_ids: [2,4,6,8,10]
                  }
              },
             users: {
                 1: {
                    id: 1,
                    username: 'king_kafele42',
                    authored_comments: [1,3,5,6],
                    created_projects: [1],
                    backed_projects: [2]
                 }, 
                 2: {
                    id: 2,
                    username: 'kangaroo_andy2',
                    authoredCommentIds: [2,4,6,7],
                    created_projects: [2],
                    backed_projects: [1]
                    }
              },
              comments: {
                  1: {
                    id: 1,
                    body: 'This is a great idea!',
                    commenter_id: 1,
                    project_id: 2
                  }
                  2: {
                    id: 2,
                    body: 'Shut up and take my money!',
                    commenter_id: 2,
                    project_id: 1
                  }
              }
    }
    ui: {
      loading: true/false
    },
    errors: {
       login: ["Incorrect username/password combination"],
       projectForm: ["Project title/description cannot be blank"]
    },
    session: { currentUserId: 1 }
}
```