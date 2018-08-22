Generate authentication token

## Parameter not exists

<pre><code>import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;

import java.util.Date;

public class GenerateTokenSample {

    public static void main(String[] args) {
        String accessKey = "Access key";
        String secretKey = "Secret key";

        Algorithm algorithm = Algorithm.HMAC256(secretKey);

        String jwtToken = JWT.create()
                             .withClaim("access_key", accessKey)
                             .withClaim("nonce", new Date().getTime())
                             .sign(algorithm);

        String authenticationToken = "Bearer " + jwtToken;
    }
}</code></pre>

## Parameter exists

<pre><code>import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;

import java.util.Date;

public class GenerateTokenSample {

    public static void main(String[] args) {
        String accessKey = "Access key";
        String secretKey = "Secret key";

        Algorithm algorithm = Algorithm.HMAC256(secretKey);

        /* Generate query string */
        String queryString;

        String jwtToken = JWT.create()
                             .withClaim("access_key", accessKey)
                             .withClaim("nonce", new Date().getTime())
                             .withClaim("query", queryString)
                             .sign(algorithm);

        String authenticationToken = "Bearer " + jwtToken;
    }

}</code></pre>