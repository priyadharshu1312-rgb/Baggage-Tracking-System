# Baggage-Tracking-System
Console-based Java Baggage Tracking System. Supports passenger &amp; bag registration, checkpoint movement logs, bag location, and lost/damage claim handling. Demonstrates OOP concepts like inheritance, polymorphism, method overloading/overriding, and encapsulation.
package javaassignment;
import java.util.*;

/**
 * BaggageAppMain.java
 * Console-based Baggage Tracking & Claim System
 *
 * Compile & run:
 *   javac BaggageAppMain.java
 *   java BaggageAppMain
 */
public class BaggageAppMain {
    public static void main(String[] args) {
        BaggageService service = new BaggageService();

        // Create passenger
        Passenger p1 = new Passenger("P001", "Alice", "AI202", "alice@example.com");
        Passenger p2 = new Passenger("P002", "Bob", "AI202", "bob@example.com");

        // Register baggage
        Baggage b1 = new Baggage("BAG001", 18.5, p1, "DEL→BLR");
        Baggage b2 = new Baggage("BAG002", 22.0, p2, "DEL→BLR");
        service.registerBag(p1, b1);
        service.registerBag(p2, b2);

        // Define checkpoints
        Checkpoint checkIn = new Checkpoint("C1", "Check-in");
        Checkpoint security = new Checkpoint("C2", "Security");
        Checkpoint loading = new Checkpoint("C3", "Loading");

        // Update movement (demonstrating overloading)
        service.updateMovement("BAG001", checkIn);
        service.updateMovement("BAG001", security);
        service.updateMovement("BAG002", "C1"); // by ID
        service.updateMovement("BAG002", "C2");

        // Locate bag
        service.locateBag("BAG001");
        service.locateBag("BAG002");

        // Raise claims
        Claim c1 = new LossClaim("CLM001", b1, "Lost during transfer");
        Claim c2 = new DamageClaim("CLM002", b2, "Wheel broken");
        service.raiseClaim(p1, c1);
        service.raiseClaim(p2, c2);

        // Settle claims
        service.settleClaims();

        // Print summaries
        service.printBagHistory("BAG001");
        service.printBagHistory("BAG002");
        service.printClaimSummaries();
    }
}

/* ---------------- Passenger ---------------- */
class Passenger {
    private String paxId;
    private String name;
    private String flightNo;
    private String contact;
    private List<Claim> claims;

    public Passenger(String paxId, String name, String flightNo, String contact) {
        this.paxId = paxId;
        this.name = name;
        this.flightNo = flightNo;
        this.contact = contact;
        this.claims = new ArrayList<>();
    }

    // ≥5 methods
    public String getPaxId() { return paxId; }
    public String getName() { return name; }
    public String getFlightNo() { return flightNo; }
    public String getContact() { return contact; }
    public List<Claim> getClaims() { return claims; }

    public void addClaim(Claim c) { claims.add(c); }

    @Override
    public String toString() {
        return name + " (" + paxId + ", Flight: " + flightNo + ")";
    }
}

/* ---------------- Baggage ---------------- */
class Baggage {
    private String bagTag;
    private double weight;
    private Passenger owner;
    private String route;
    private String status;
    private List<String> history;

    public Baggage(String bagTag, double weight, Passenger owner, String route) {
        this.bagTag = bagTag;
        this.weight = weight;
        this.owner = owner;
        this.route = route;
        this.status = "Registered";
        this.history = new ArrayList<>();
        addHistory("Bag registered");
    }

    // ≥5 methods
    public String getBagTag() { return bagTag; }
    public double getWeight() { return weight; }
    public Passenger getOwner() { return owner; }
    public String getRoute() { return route; }
    public String getStatus() { return status; }

    // encapsulated: only Baggage can change its own status
    public void updateStatus(String status, String checkpoint) {
        this.status = status;
        addHistory("Moved to " + checkpoint + " → Status: " + status);
    }

    private void addHistory(String log) {
        history.add(new Date() + " - " + log);
    }

    public List<String> getHistory() { return history; }

    @Override
    public String toString() {
        return "Bag " + bagTag + " (" + weight + "kg, " + route + ", Status: " + status + ")";
    }
}

/* ---------------- Checkpoint ---------------- */
class Checkpoint {
    private String id;
    private String name;
    private List<String> logs;

    public Checkpoint(String id, String name) {
        this.id = id;
        this.name = name;
        this.logs = new ArrayList<>();
    }

    // ≥5 methods
    public String getId() { return id; }
    public String getName() { return name; }
    public void addLog(String bagTag) {
        logs.add(new Date() + " - " + bagTag + " passed " + name);
    }
    public List<String> getLogs() { return logs; }

    @Override
    public String toString() {
        return name + " (" + id + ")";
    }
}

/* ---------------- Claim (Base) ---------------- */
abstract class Claim {
    protected String claimId;
    protected Baggage baggage;
    protected String description;
    protected String status;
    protected double payout;

    public Claim(String claimId, Baggage baggage, String description) {
        this.claimId = claimId;
        this.baggage = baggage;
        this.description = description;
        this.status = "Open";
        this.payout = 0.0;
    }

    // ≥5 methods
    public String getClaimId() { return claimId; }
    public Baggage getBaggage() { return baggage; }
    public String getDescription() { return description; }
    public String getStatus() { return status; }
    public double getPayout() { return payout; }

    public void closeClaim() { this.status = "Closed"; }

    // Method Overriding
    public abstract void settleClaim();

    @Override
    public String toString() {
        return claimId + " | Bag: " + baggage.getBagTag() + " | " + description + " | Status: " + status + " | Payout: " + payout;
    }
}

class LossClaim extends Claim {
    public LossClaim(String claimId, Baggage baggage, String description) {
        super(claimId, baggage, description);
    }

    @Override
    public void settleClaim() {
        payout = baggage.getWeight() * 1000; // full compensation
        status = "Settled";
    }
}

class DamageClaim extends Claim {
    public DamageClaim(String claimId, Baggage baggage, String description) {
        super(claimId, baggage, description);
    }

    @Override
    public void settleClaim() {
        payout = baggage.getWeight() * 300; // partial compensation
        status = "Settled";
    }
}

/* ---------------- BaggageService ---------------- */
class BaggageService {
    private Map<String, Passenger> passengers;
    private Map<String, Baggage> bags;
    private Map<String, Checkpoint> checkpoints;

    public BaggageService() {
        passengers = new HashMap<>();
        bags = new HashMap<>();
        checkpoints = new HashMap<>();
        // preload some checkpoints
        checkpoints.put("C1", new Checkpoint("C1", "Check-in"));
        checkpoints.put("C2", new Checkpoint("C2", "Security"));
        checkpoints.put("C3", new Checkpoint("C3", "Loading"));
    }

    // Register baggage
    public void registerBag(Passenger p, Baggage b) {
        passengers.put(p.getPaxId(), p);
        bags.put(b.getBagTag(), b);
        System.out.println("Registered " + b + " for " + p);
    }

    // Overloaded updateMovement
    public void updateMovement(String bagTag, String checkpointId) {
        Checkpoint cp = checkpoints.get(checkpointId);
        if (cp != null) updateMovement(bagTag, cp);
    }

    public void updateMovement(String bagTag, Checkpoint cp) {
        Baggage b = bags.get(bagTag);
        if (b != null) {
            b.updateStatus("At " + cp.getName(), cp.getName());
            cp.addLog(bagTag);
            System.out.println("Bag " + bagTag + " moved through " + cp);
        }
    }

    // Locate bag
    public void locateBag(String bagTag) {
        Baggage b = bags.get(bagTag);
        if (b != null) {
            System.out.println("Location of " + bagTag + ": " + b.getStatus());
        }
    }

    // Raise claim
    public void raiseClaim(Passenger p, Claim c) {
        p.addClaim(c);
        System.out.println("Claim raised: " + c + " by " + p.getName());
    }

    // Settle claims for all passengers
    public void settleClaims() {
        for (Passenger p : passengers.values()) {
            for (Claim c : p.getClaims()) {
                if (c.getStatus().equals("Open")) {
                    c.settleClaim(); // polymorphism dispatch
                    System.out.println("Claim settled: " + c);
                }
            }
        }
    }

    // Print history of a bag
    public void printBagHistory(String bagTag) {
        Baggage b = bags.get(bagTag);
        if (b != null) {
            System.out.println("\nHistory of " + bagTag + ":");
            for (String h : b.getHistory()) System.out.println("  " + h);
        }
    }

    // Print all claim summaries
    public void assignment() {
        System.out.println("\n=== Claim Summaries ===");
        for (Passenger p : passengers.values()) {
            for (Claim c : p.getClaims()) {
                System.out.println(p.getName() + ": " + c);
            }
        }
    }
}

