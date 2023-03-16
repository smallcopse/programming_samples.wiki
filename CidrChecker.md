IPアドレスチェック

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
    public static void main(String[] args) {
        String ipAddress = "192.168.1.1";

        // Regular expression pattern for a valid IP address
        String pattern = "^(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$";

        Pattern p = Pattern.compile(pattern);
        Matcher m = p.matcher(ipAddress);

        if (m.matches()) {
            System.out.println(ipAddress + " is a valid IP address");
        } else {
            System.out.println(ipAddress + " is not a valid IP address");
        }
    }
}
```

CidrChecker

```java
import java.net.InetAddress;
import java.net.UnknownHostException;

public class CidrChecker {
    public static boolean isInRange(String cidr, String ipAddress) {
        try {
            InetAddress address = InetAddress.getByName(ipAddress);
            int prefix;
            int maskBitLength;
            String[] cidrParts = cidr.split("/");
            InetAddress cidrAddress = InetAddress.getByName(cidrParts[0]);
            prefix = Integer.parseInt(cidrParts[1]);
            maskBitLength = prefix;
            byte[] cidrIp = cidrAddress.getAddress();
            byte[] ip = address.getAddress();

            int bitsToCompare = (maskBitLength / 8);

            for (int i = 0; i < bitsToCompare; i++) {
                if (cidrIp[i] != ip[i]) {
                    return false;
                }
            }

            int bitsCompared = bitsToCompare * 8;
            int remainingBits = maskBitLength - bitsCompared;

            if (remainingBits > 0) {
                int cidrMask = 0xFF << (8 - remainingBits);
                int cidrOctet = cidrIp[bitsToCompare] & 0xff;
                int ipOctet = ip[bitsToCompare] & 0xff;

                if ((cidrOctet & cidrMask) != (ipOctet & cidrMask)) {
                    return false;
                }
            }

            return true;
        } catch (UnknownHostException e) {
            return false;
        }
    }

    public static void main(String[] args) {
        String cidr = "192.168.0.0/24";
        String ipAddress = "192.168.0.1";

        boolean isInRange = isInRange(cidr, ipAddress);
        System.out.println(ipAddress + " is in range " + cidr + ": " + isInRange);
    }
}
```