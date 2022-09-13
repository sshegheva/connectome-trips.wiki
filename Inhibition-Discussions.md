Definitions:

- Inhibition is a mechanism to suppress a response with certain characteristics. 

Types of inhibitions:

- PropertyValue-based: an inhibition is applied to a single or multiple Properties (negative weight reflects the magnitude of the suppression)
- PropertyValue-based (relative to the size/dynamic): inhibition magnitude is scaled based on the node size  
- No Recommendation Use Case 
- FeatureSaturation based: an inhibition is applied to nodes that have a large number of features. Consider saturation of properties vs property values (keyword moderation). Noise context. 
- Connectivity-based: an inhibition is applied to the nodes as a function of their number of connections with other nodes. This controls for popularity.
- Diversification-based: an inhibition is applied to the recommendation set to diversify the range of nodes given in the same recommendation. Note: has to take into account preference for diversity. 
- Age-based: an inhibition is applied to the older nodes to bias towards more recent content 
- Frequency-based: an inhibition is applied to the nodes that get recommended frequently. Habituation. To support the exploration. Explore vs Exploit. Fatique.     
- Time-based: Gradual diversification  
- Constraint-based inhibition: Resource level restriction 
- Seasonal/time of day inhibition. 
- Cooling off period inhibition?
- Known concept inhibition?
- Inhibition on the likelihood of the event (r2d2 case with the number of states) 

Note: RPV use case is taken care of by PropertyValues