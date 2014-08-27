Collaborative filtering uses the intelligence of the crowd to suggest items to others. Users provide reviews about certain item based on their interest. Every users review is important but some users give well explained review about items. We need the review of those users to use it for recommending to other users.

User reputation is built based on the following criteria:

1. number of useful votes
2. number of reviews
3. number of fans
4. average rating

The [result](https://github.com/misgna/myworks/blob/master/user_reputation) is in the following format:
`user_id,review_count,average_rating,useful_votes,fans`

The above result contains different figures. The next step will be converting the figures into three user reputation level beginner, intermediate and advanced. This reputation will be used as a weight for sorting the recommendation.