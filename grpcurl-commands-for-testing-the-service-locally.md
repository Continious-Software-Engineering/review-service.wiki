## Setup
- Download the [grpcurl binaries](https://github.com/fullstorydev/grpcurl/releases).
- Extract the zip and add grpcurl to path/system variables. 
- Start the service locally (see here [Getting Started](https://github.com/Continious-Software-Engineering/review-service/wiki/Getting-Started)).

## Example Commands for Testing
### Call AddReview
```sh
$  grpcurl -d '{\"product_id\": \"1\", \"user_id\": \"1\", \"rating\": \"1\", \"description\": \"1\"}' -plaintext localhost:9090 ReviewService.AddReview
```

### Call GetReviews
```sh
$  grpcurl -d '{\"product_id\": \"1\"}' -plaintext localhost:9090 ReviewService.GetReviews
```

### Call GetReview
```sh
$  grpcurl -d '{\"review_id\": \"1\"}' -plaintext localhost:9090 ReviewService.GetReview
```
### Call UpdateReview
```sh
$  grpcurl -d '{\"review_id\": \"1\", \"user_id\": \"1\", \"rating\": \"1\", \"description\": \"1\"}' -plaintext localhost:9090 ReviewService.AddReview
```