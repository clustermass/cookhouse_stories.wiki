```
entities:{
  users:{
       1:{id: 1,
        username: user,
        favoriteRecs:[54,17,89]
       }
  }
  recipes:{
      1:{id: 1,
       authorId: 1,
       title: Chackshuka,
       mainPicture_url: 'http://kitchenstories/img/05.jpg',
       cookingTime: 45,
       difficultyId: 1,
       cuisineId: 5,
       categoryId: 2,
       mainIngridient: 3,
       dietId: 3,
       step_id: 45
       } 
  }
  steps:{
      1:{id: 1,  
       body: 'Take two eggs, ...',
       videoId: 5
      }
  }
  videos:{
     1:{ id: 1,
       author_id: 1,
       title: null, 	
       video_url: 'http://youtube/watch?=323423'
       }
  }
  comments:{
     1:{user_id: 1,
      recepie_id: 2,
      body: 'This is great recipe!'
      }
  }
  categories:{
     1:{id: 1,
      name: 'Breakfast'
      }
  }		

  diets:{
     1:{
      id:1,
      name: 'Vegan'
     }
  }		
  cuisines:{
     1:{
      id:1,
      name: 'Middle Eastern'
     }
  }		
  ingredients:{
     1:{
      id:1,
       name: 'onion' 
      }

  } 
   measurings:{
     1:{
      id:1,
      name:'table spoon'
    } 
  }		
   difficulties:{
      1:{
      id:1,
      level:'Easy'
    }
  }

}
 session{
        currentUserId:1 
 }
}
```