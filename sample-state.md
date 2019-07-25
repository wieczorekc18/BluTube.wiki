# Sample State


{
    entities: {
        users: {
            1: {
                id: 1,
                username: "JohnDoe",
                uploaded_videosIds: [1, 2]     
            },
            2: {
                id: 2,
                username: "JaneDoe",
                uploaded_videosIds: [3]  
            }
            3: {
                id: 3,
                username: "JamesDoe",
                uploaded_videosIds: [4, 5, 6, 7]
            },
            
        }
        videos: {
            1: {
                id: 1,
                uploader_id: 1,
                title: "How to make tomato sauce",
                description: "Cook along for a simple tomato sauce",
                length: 4:35
            }
            2: {
                id: 2,
                uploader_id: 1,
                title: "How to cook pasta",
                description: "Cook along for cooking pasta",
                length: 5:42
            }
            3: {
                id: 3,
                uploader_id: 2,
                title: "Basketball trick shots",
                description: "Cool trick shots with some friends",
                length: 2:50
            }
            4: {
                id: 4,
                uploader_id: 3,
                title: "Catching huge marlin",
                description: "Fishing trip: we caught marlin!",
                length: 15:48
            }
            5: {
                id: 5,
                uploader_id: 3,
                title: "Salmon on the fly",
                description: "Fly fishing for salmon in Alaska",
                length: 20:05
            }
            6: {
                id: 6,
                uploader_id: 3,
                title: "Big snook in FL",
                description: "Catching snook with the fellas in the Gulf of Mexico",
                length: 11:23
            }
            7: {
                id: 7,
                uploader_id: 3,
                title: "WAHOO",
                description: "Catching Wahoo in the carribean",
                length: 13:25
            }
        }
        likes: {
            1: {
                id: 1,
                video_id: 7,
                liked?: true
            }
            2: {
                id: 2,
                video_id: 7,
                liked?: false
            }
            3: {
                id: 3,
                video_id: 6,
                liked?: true
            }
        }
        comments: {
            1: {
                id: 1,
                author_id: 1,
                video_id: 7,
                body: "Awesome!"
            }
            2: {
                id: 2,
                author_id: 3,
                video_id: 7,
                body: "Thanks!"
                parent_comment_id: 1
            }
        }

    }
}