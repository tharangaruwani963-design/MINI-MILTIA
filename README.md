package lab.security.militia;

import java.security.MessageDigest;
import java.util.*;

/** Self-contained simulated client plus the server-side checks that audit it. */
public class Sim {
    public static final int MAX_HP = 100, MAX_AMMO = 30, MAX_DAMAGE = 25, MAX_STEP = 10;
    public final Map<String, Boolean> flags = new LinkedHashMap<>();
    public final List<String> log = new ArrayList<>();
    public int hp = MAX_HP, ammo = MAX_AMMO, x, shots, damage, alerts;

    public Sim() { reset(); }

    public void reset() {
        for (String k : new String[]{"godMode", "infiniteAmmo", "damageBoost", "speedBoost", "tampered"}) flags.put(k, false);
        for (String k : new String[]{"checkHealth", "checkAmmo", "checkDamage", "checkSpeed", "checkClient"}) flags.put(k, true);
        respawn();
    }
    public boolean on(String k) { return Boolean.TRUE.equals(flags.get(k)); }
    public void add(String s) { log.add(0, s); if (log.size() > 100) log.remove(100); }
    private void flag(String check, String msg) { if (on(check)) { alerts++; add("⚠ ALERT " + msg); } }
    public void respawn() { hp = MAX_HP; ammo = MAX_AMMO; x = shots = damage = alerts = 0; log.clear(); }

    public void takeHit() {
        if (hp == 0) { add("Player is down. Respawn."); return; }
        int before = hp;
        if (!on("godMode")) hp = Math.max(0, hp - 20);
        add("Hit for 20: HP " + before + " → " + hp);
        if (hp == before) flag("checkHealth", "health: damage was ignored");
    }
    public void shoot() {
        if (hp == 0) { add("Player is down. Respawn."); return; }
        if (on("infiniteAmmo")) ammo = 999;
        else {
            ammo = Math.min(ammo, MAX_AMMO);
            if (ammo == 0) { add("Out of ammo. Reload."); return; }
            ammo--;
        }
        int dealt = on("damageBoost") ? 250 : MAX_DAMAGE;
        shots++; damage += dealt;
        add("Shot: " + dealt + " damage, ammo " + ammo);
        if (ammo < 0 || ammo > MAX_AMMO) flag("checkAmmo", "ammo: impossible value " + ammo);
        if (dealt > MAX_DAMAGE) flag("checkDamage", "damage: " + dealt + " exceeds " + MAX_DAMAGE);
    }
    public void reload() { ammo = MAX_AMMO; add("Reloaded"); }
    public void move() {
        int step = on("speedBoost") ? 50 : MAX_STEP;
        x += step;
        add("Moved " + step + " to x=" + x);
        if (step > MAX_STEP) flag("checkSpeed", "movement: step " + step + " exceeds " + MAX_STEP);
    }
    public void verifyClient() {
        boolean ok = sha("lab-client-1.0").equals(sha(on("tampered") ? "lab-client-1.0+patch" : "lab-client-1.0"));
        add("Integrity check: " + (ok ? "hash matches" : "hash MISMATCH"));
        if (!ok) flag("checkClient", "client: modified build detected");
    }
    static String sha(String s) {
        try { return Arrays.toString(MessageDigest.getInstance("SHA-256").digest(s.getBytes("UTF-8"))); }
        catch (Exception e) { throw new IllegalStateException(e); }
    }
}
