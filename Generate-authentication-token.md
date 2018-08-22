Generate authentication token

<pre><code>import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;

import java.util.Date;

public class OpenApiSample {

    public static void main(String[] args) {
        String accessKey = "발급받은 Access key";
        String secretKey = "발급받은 Secret key";

        Algorithm algorithm = Algorithm.HMAC256(secretKey);

        String jwtToken = JWT.create()
                             .withClaim("access_key", accessKey)
                             .withClaim("nonce", new Date().getTime())
                             .sign(algorithm);

        String authenticationToken = "Bearer " + jwtToken;
    }
}</code></pre>