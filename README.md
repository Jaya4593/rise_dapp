# Aptos Resource Empire DApp

A decentralized resource management and trading game built on the Aptos blockchain where players can gather resources and create trade offers with other players.

## Project Description

Aptos Resource Empire DApp is a blockchain-based resource management game that allows players to gather valuable resources (wood, stone, and gold) and engage in peer-to-peer trading. The game leverages the Aptos blockchain's capabilities to provide transparent, secure, and decentralized gameplay where all player actions and trades are recorded immutably on-chain.

## Project Vision

Our vision is to create an engaging, fair, and transparent resource management ecosystem where players can:
- Build their resource empire through strategic gathering and trading
- Participate in a player-driven economy with real ownership of digital assets
- Experience blockchain gaming with minimal friction and maximum security
- Foster a community-driven marketplace where supply and demand determine value

The game aims to demonstrate the potential of blockchain technology in creating truly decentralized gaming experiences where players have full control over their in-game assets.

## Key Features

### 🎮 **Resource Gathering System**
- Gather three types of resources: Wood, Stone, and Gold
- Time-based cooldown mechanism (60 seconds between gatherings)
- Starting resources provided to new players (100 Wood, 50 Stone, 10 Gold)
- Incremental resource collection (10 Wood, 5 Stone, 1 Gold per gathering)

### 💼 **Player Inventory Management**
- Personal inventory stored on-chain for each player
- Real-time tracking of resource quantities
- Automatic initialization for new players
- Timestamp tracking for gathering cooldowns

### 🤝 **Decentralized Trading System**
- Create trade offers specifying offered and requested resources
- Peer-to-peer trading without intermediaries
- Resource validation before trade offer creation
- Trade offers stored on-chain for transparency

### 📊 **Event Tracking & Analytics**
- Real-time event emission for resource gathering activities
- Trade offer creation events for marketplace transparency
- On-chain event history for game analytics
- Player activity tracking

### 🔒 **Security Features**
- Resource amount validation before trades
- Cooldown enforcement to prevent resource farming
- Address-based access control
- Input validation for trade parameters

## Future Scope

### Phase 1: Enhanced Gameplay
- **Resource Upgrades**: Implement tools and upgrades to increase gathering efficiency
- **Building System**: Allow players to construct buildings that generate passive income
- **Quest System**: Introduce missions and objectives for additional rewards
- **Resource Rarity**: Implement rare resources with special properties

### Phase 2: Advanced Trading
- **Trade Execution**: Complete the trading system with automatic trade fulfillment
- **Auction System**: Implement time-based auctions for rare resources
- **Trade History**: Track and display historical trade data
- **Price Discovery**: Implement dynamic pricing based on supply and demand

### Phase 3: Social Features
- **Guilds/Alliances**: Allow players to form groups for collaborative gameplay
- **Leaderboards**: Ranking system based on resource wealth and trading success
- **Social Trading**: Share and discover popular trade offers
- **Achievement System**: Reward players for milestones and accomplishments

### Phase 4: Advanced Economics
- **Resource Consumption**: Implement ways to use resources for upgrades and buildings
- **Economic Balancing**: Dynamic resource generation rates based on player activity
- **Seasonal Events**: Limited-time events with special rewards and mechanics
- **Cross-Chain Integration**: Explore bridging to other blockchain networks

### Phase 5: Mobile & Web Integration
- **Mobile App**: Native mobile application for iOS and Android
- **Web Dashboard**: Comprehensive web interface for advanced trading and analytics
- **API Development**: Public APIs for third-party integrations
- **NFT Integration**: Convert rare resources or achievements into NFTs

## Contract Details

### Module Information
- **Module Name**: `resource_game::resource_manager`
- **Blockchain**: Aptos
- **Language**: Move

### Core Structures

#### PlayerInventory
```move
struct PlayerInventory has key {
    wood: u64,
    stone: u64,
    gold: u64,
    last_gathered: u64,
}
```

#### TradeOffer
```move
struct TradeOffer has key, store {
    creator: address,
    offered_resource: String,
    offered_amount: u64,
    requested_resource: String,
    requested_amount: u64,
}
```

#### GameState
```move
struct GameState has key {
    trade_offers: vector<TradeOffer>,
    resources_gathered_events: event::EventHandle<ResourcesGathered>,
    trade_offer_created_events: event::EventHandle<TradeOfferCreated>,
}
```

### Public Functions

#### `init_player_inventory(sender: &signer)`
Initializes a new player's inventory with starting resources:
- Wood: 100
- Stone: 50  
- Gold: 10

#### `gather_resources(sender: &signer)`
Allows players to gather resources with a 60-second cooldown:
- Adds 10 Wood, 5 Stone, and 1 Gold to inventory
- Emits ResourcesGathered event
- Updates last_gathered timestamp

#### `create_trade_offer(sender, offered_resource, offered_amount, requested_resource, requested_amount)`
Creates a new trade offer:
- Validates player has sufficient resources to offer
- Deducts offered resources from player inventory
- Stores trade offer in global state
- Emits TradeOfferCreated event

### Events

- **ResourcesGathered**: Emitted when a player gathers resources
- **TradeOfferCreated**: Emitted when a new trade offer is created

### Error Codes
- `1`: Cooldown period not met (60 seconds required between gatherings)
- `2`: Insufficient resources for trade offer
- `3`: Invalid resource type specified

### Dependencies
- `std::string`: String handling utilities
- `std::vector`: Vector operations
- `aptos_framework::account`: Account management
- `aptos_framework::event`: Event handling
- `aptos_framework::signer`: Signer utilities
- `aptos_framework::timestamp`: Timestamp functionality

**TransactionImage**
![alt text](image.png)
