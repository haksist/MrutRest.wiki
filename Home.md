Welcome to the MrutRest wiki!

Creating Rest controller with NewtonsoftJsonConverter json serializer

    MrutRest rest = new MrutRest("your-base-url", new NewtonsoftJsonConverter());
    rest.AddGlobalHeader("Content-Type", "application/json"); // adding some global headers

Performing Get request

    rest.RequestGet<User>(
            response => { 
                if(response.IsSuccess){
                    User myUser = response.Data;
                }else{
                    string errorString = string.isNullOrEmpty(response.ErrorBody.TextData) ? 
                    response.Message : 
                    response.ErrorBody.TextData;
                }
            }, 
            exception => { 
                string internalErrorString = exception.Message;
            }, 
            "request-path", queryParams-optional, Headers-optional);

Performing Post request

    User user = new User {Name = "MyUser", Email = "MyEmail"};
    rest.RequestPost<User>(
            response => { 
                if(response.IsSuccess){
                    User myUser = response.Data;
                }else{
                    string errorString = string.isNullOrEmpty(response.ErrorBody.TextData) ? 
                    response.Message : 
                    response.ErrorBody.TextData;
                }
            }, 
            exception => { 
                string internalErrorString = exception.Message;
            }, 
            "request-path", user, queryParams-optional, new Dictionary<string, string>{{"SECRET-KEY","my-secret-key"}}));

Getting Non Json response

    rest.RequestGet<ResponseBody>(
            response => { 
                if(response.IsSuccess){
                    byte[] bynaryData = response.Data;
                    string dataAsString = response.TextData;
                }else{
                    string errorString = string.isNullOrEmpty(response.ErrorBody.TextData) ? 
                    response.Message : 
                    response.ErrorBody.TextData;
                }
            }, 
            exception => { 
                string internalErrorString = exception.Message;
            }, 
            "request-path", queryParams-optional, Headers-optional);

Using Custom Serializer
       
    class MyCustomXmlSerializer : AbstractObjectConverter{
        public override T ToObject<T>(string data) {
            // convert xml string to object of type T
        }

        public override string ToString(object obj) {
            // convert object to xml string
        }
    } 

    MrutRest rest = new MrutRest("your-base-url", new MyCustomXmlSerializer());