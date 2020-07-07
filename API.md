Import with maven
To import HideItem, simply add the following code to your pom.xml.
```xml
<repositories>
    <repository>
        <id>hideitem</id>
        <url>https://repo.vomarek.com/repository/hideitem/</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>com.vomarek.hideitem</groupId>
        <artifactId>HideItem</artifactId>
        <version>{VERSION}</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```
How to use it?
You simply use one of following methods
```java
package com.vomarek.hideitem;

public class HideItem extends JavaPlugin {

    /**
     * Using this method you can set visibility of other players for player.<br>
     * Player will see vanished players if has hideitem.seevanished permission.<br>
     * No message is sent to player!
     *
     * @param player who to set visibility of others to
     * @param hidden should player have hidden players?
     */

    public static void setHiddenState(Player player, Boolean hidden);
    
    /**
     * Using this method you can hide players for specific player.<br>
     * No message is sent to player!
     *
     * @param player Player who you want to hide others to
     */
    public static void hideFor(Player player);
    
    /**
     * Using this method you can show players for specific player.<br>
     * Player will see vanished players if has hideitem.seevanished permission.<br>
     * No message is sent to player!
     *
     * @param player Player who you want to show others to
     */
    public static void showFor(Player player);
}
```