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

```java
import java.net.InetAddress;
import java.net.UnknownHostException;
import java.util.Arrays;
import org.apache.commons.net.util.SubnetUtils;

public class CIDRChecker {

  public static boolean isInRange(String cidr, String ipAddress) throws UnknownHostException {
    InetAddress inetAddress = InetAddress.getByName(ipAddress);
    SubnetUtils subnetUtils = new SubnetUtils(cidr);
    return subnetUtils.getInfo().isInRange(inetAddress.getHostAddress());
  }

  public static boolean isInRangeIPv6(String cidr, String ipAddress) throws UnknownHostException {
    InetAddress inetAddress = InetAddress.getByName(ipAddress);
    String[] cidrParts = cidr.split("/");
    int prefixLength = Integer.parseInt(cidrParts[1]);
    byte[] networkBytes = Arrays.copyOf(inetAddress.getAddress(), inetAddress.getAddress().length);
    for (int i = 0; i < prefixLength / 8; i++) {
      networkBytes[i] &= cidrParts[0].getBytes()[i];
    }
    if (prefixLength % 8 != 0) {
      int remainingBits = 8 - prefixLength % 8;
      byte mask = (byte) (0xFF << remainingBits);
      networkBytes[prefixLength / 8] &= mask;
    }
    byte[] networkAddress = InetAddress.getByName(cidrParts[0]).getAddress();
    return Arrays.equals(networkBytes, networkAddress);
  }

  public static void main(String[] args) throws UnknownHostException {
    String cidr = "192.168.1.0/24";
    String ipAddress = "192.168.1.100";
    if (isInRange(cidr, ipAddress)) {
      System.out.println(ipAddress + " is in range " + cidr);
    } else {
      System.out.println(ipAddress + " is not in range " + cidr);
    }

    cidr = "2001:db8:abcd:0012::0/64";
    ipAddress = "2001:db8:abcd:0012::1234";
    if (isInRangeIPv6(cidr, ipAddress)) {
      System.out.println(ipAddress + " is in range " + cidr);
    } else {
      System.out.println(ipAddress + " is not in range " + cidr);
    }
  }
}
```