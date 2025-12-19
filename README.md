# Smart Home Automation Simulator

A comprehensive smart home automation system built with Java backend and Next.js frontend, featuring real-time WebSocket communication, energy analytics, and scene management.

## Project Overview

This project demonstrates Object-Oriented Programming principles through a fully functional smart home simulator with:

- **Java Backend**: Spring Boot REST API with WebSocket support
- **Next.js Frontend**: Modern React-based dashboard with real-time updates
- **Real-time Communication**: WebSocket integration for live automation notifications
- **Energy Analytics**: Visual charts showing consumption and cost analysis
- **Scene Management**: One-click control of multiple devices

## Features

### 1. Real-Time Automation with WebSocket
- Live updates when automation rules trigger
- Toast notifications for device state changes
- Activity log showing all actions in real-time
- WebSocket connection to Java backend

### 2. Energy Dashboard with Charts
- **Pie Chart**: Energy consumption by room
- **Bar Chart**: Top energy-consuming devices
- **Line Chart**: 24-hour usage trends
- **Cost Analysis**: Daily and monthly projections ($0.12/kWh)

### 3. Scene/Mode System
- **6 Pre-configured Scenes**:
  - Welcome Home: Entry lights, unlock door, comfortable temp
  - Away Mode: All off, doors locked, cameras recording
  - Good Night: Dim lights, locked doors, sleep temperature
  - Movie Time: Dim lights, TV on, optimal viewing
  - Party Mode: Bright colorful lighting
  - Focus Mode: Bright lights, no distractions
- One-click activation of multiple devices
- Visual feedback showing active scene

### 4. Device Management
- **Multiple Device Types**: Lights, Thermostats, Smart TVs, Motion Sensors, Smart Locks, Security Cameras
- **Room Organization**: Kitchen, Living Room, Bedroom, Front Door
- **Device Controls**: Brightness, temperature, volume, recording, etc.

### 5. Automation Rules
- Motion-triggered lighting
- Scheduled actions (time-based)
- Enable/disable individual rules
- Create custom automation flows

## Project Structure

\`\`\`
├── scripts/java/                 # Java backend classes
│   ├── SmartDevice.java         # Abstract base class
│   ├── Light.java               # Light device implementation
│   ├── Thermostat.java          # Thermostat implementation
│   ├── SmartTV.java             # Smart TV implementation
│   ├── MotionSensor.java        # Motion sensor
│   ├── SmartLock.java           # Smart lock
│   ├── SecurityCamera.java      # Security camera
│   ├── Room.java                # Room container
│   ├── Home.java                # Home structure
│   ├── AutomationRule.java      # Automation logic
│   ├── Scene.java               # Scene management
│   ├── DeviceController.java    # Central controller
│   ├── ActivityLog.java         # Activity logging
│   └── Exceptions/              # Custom exceptions
│
├── app/
│   ├── page.tsx                 # Main dashboard page
│   ├── layout.tsx               # App layout
│   └── globals.css              # Global styles
│
├── components/
│   ├── dashboard-overview.tsx   # Stats cards
│   ├── rooms-view.tsx           # Room grid
│   ├── energy-dashboard.tsx     # Energy charts
│   ├── scenes-view.tsx          # Scene cards
│   ├── automation-view.tsx      # Automation rules
│   ├── activity-log.tsx         # Activity timeline
│   └── ui/                      # shadcn/ui components
│
├── hooks/
│   ├── use-device-stats.ts      # Device statistics hook
│   └── use-energy-data.ts       # Energy data hook
│
└── lib/
    ├── api.ts                   # API client for Java backend
    └── utils.ts                 # Utility functions
\`\`\`

## OOP Principles Demonstrated

### 1. Abstraction
- `SmartDevice` abstract class with abstract methods
- Forces subclasses to implement core functionality

### 2. Inheritance
- All device types extend `SmartDevice`
- Inherit common properties: id, name, online, active

### 3. Polymorphism
- Device-specific implementations of `turnOn()`, `turnOff()`, `getStatus()`
- Method overriding in each device class

### 4. Interfaces
- `Controllable`: Remote control capability
- `EnergyConsumer`: Energy tracking
- `Schedulable`: Schedule support

### 5. Encapsulation
- Private fields with public getters/setters
- Data validation in setter methods

### 6. Composition
- `Room` contains multiple `SmartDevice` objects
- `Home` contains multiple `Room` objects
- `DeviceController` manages `Home`, rules, and scenes

### 7. Exception Handling
- Custom exceptions: `DeviceNotFoundException`, `InvalidOperationException`, `DeviceOfflineException`
- Proper error handling throughout

### 8. Collections
- `ArrayList` for managing device lists
- `HashMap` for room and device lookups
- Stream API for filtering and searching

## Setup Instructions

### Backend (Java)

1. **Requirements**:
   - Java 17 or higher
   - Maven or Gradle
   - Spring Boot 3.x

2. **Create Spring Boot Project**:
   \`\`\`bash
   # Using Spring Initializr or IDE
   - Dependencies: Spring Web, Spring WebSocket, Lombok (optional)
   \`\`\`

3. **Add Java Classes**:
   - Copy all files from `scripts/java/` to `src/main/java/com/smarthome/`
   - Organize by package structure

4. **Create REST Controllers**:
   \`\`\`java
   @RestController
   @RequestMapping("/api")
   @CrossOrigin(origins = "http://localhost:3000")
   public class SmartHomeController {
       
       private DeviceController deviceController;
       
       @Autowired
       private SimpMessagingTemplate messagingTemplate;
       
       @PostConstruct
       public void init() {
           Home home = SmartHomeSimulator.initializeHome();
           deviceController = SmartHomeSimulator.initializeController(home);
       }
       
       @GetMapping("/devices")
       public List<SmartDevice> getDevices() {
           return deviceController.getHome().getAllDevices();
       }
       
       @PostMapping("/devices/{id}/control")
       public void controlDevice(@PathVariable String id, 
                                 @RequestBody ControlRequest request) {
           deviceController.controlDevice(id, request.getCommand(), request.getValue());
           
           // Send WebSocket notification
           messagingTemplate.convertAndSend("/topic/devices", 
               new DeviceUpdate(id, request.getCommand()));
       }
       
       // ... more endpoints
   }
   \`\`\`

5. **Configure WebSocket**:
   \`\`\`java
   @Configuration
   @EnableWebSocketMessageBroker
   public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
       
       @Override
       public void configureMessageBroker(MessageBrokerRegistry config) {
           config.enableSimpleBroker("/topic");
           config.setApplicationDestinationPrefixes("/app");
       }
       
       @Override
       public void registerStompEndpoints(StompEndpointRegistry registry) {
           registry.addEndpoint("/ws")
                  .setAllowedOrigins("http://localhost:3000")
                  .withSockJS();
       }
   }
   \`\`\`

6. **Run Backend**:
   \`\`\`bash
   mvn spring-boot:run
   # or
   ./gradlew bootRun
   \`\`\`

### Frontend (Next.js)

1. **Install Dependencies**:
   \`\`\`bash
   npm install
   # or
   pnpm install
   \`\`\`

2. **Configure Environment Variables**:
   \`\`\`bash
   # Create .env.local file
   NEXT_PUBLIC_API_URL=http://localhost:8080/api
   NEXT_PUBLIC_WS_URL=ws://localhost:8080/ws
   \`\`\`

3. **Install WebSocket Libraries** (for production):
   \`\`\`bash
   npm install sockjs-client @stomp/stompjs
   \`\`\`

4. **Run Frontend**:
   \`\`\`bash
   npm run dev
   \`\`\`

5. **Open Browser**:
   \`\`\`
   http://localhost:3000
   \`\`\`

## API Endpoints

### Device Management
- `GET /api/devices` - Get all devices
- `GET /api/devices/{id}` - Get device by ID
- `POST /api/devices/{id}/control` - Control device
- `GET /api/rooms` - Get all rooms
- `GET /api/rooms/{id}` - Get room by ID

### Automation
- `GET /api/automation/rules` - Get all automation rules
- `POST /api/automation/rules` - Create new rule
- `PUT /api/automation/rules/{id}` - Update rule
- `DELETE /api/automation/rules/{id}` - Delete rule

### Scenes
- `GET /api/scenes` - Get all scenes
- `POST /api/scenes/{id}/activate` - Activate scene

### Energy Analytics
- `GET /api/energy/analytics` - Get energy consumption data

### Activity Log
- `GET /api/activity?limit=50` - Get recent activities

### WebSocket Topics
- `/topic/notifications` - Automation and system notifications
- `/topic/devices` - Device state updates
- `/topic/activity` - Activity log updates

## Demo Script for Presentation

### 1. Dashboard Overview (30 seconds)
"Welcome to our Smart Home Automation Simulator. As you can see, we have 12 devices across 4 rooms. Currently, 7 devices are active, consuming 54 watts of power."

### 2. Real-Time Automation (1 minute)
"Let me demonstrate our real-time automation. I'll simulate motion on the Living Room Motion Sensor... [click] ...and watch the ceiling light automatically turn ON. Notice the toast notification and the activity log updating in real-time. This uses WebSocket communication between our Java backend and React frontend."

### 3. Energy Dashboard (1 minute)
"Our energy dashboard provides valuable insights. This pie chart shows the Living Room uses 35% of total energy. The bar chart identifies our top consumers—the thermostats and TVs. Based on current usage, we estimate a daily cost of $0.78, projecting to $23.40 monthly."

### 4. Scene System (1 minute)
"Now for one of my favorite features—scenes. Watch what happens when I activate Movie Mode... [click] ...the lights dim to 20%, the TV turns on, and the temperature adjusts—all with one tap. This demonstrates our Scene class working with multiple devices simultaneously."

### 5. Code Walkthrough (2 minutes)
"Let me show you the code. Our SmartDevice abstract class defines the contract for all devices. Each device type—Light, Thermostat, SmartTV—extends this class and implements specific interfaces like Controllable and EnergyConsumer. This demonstrates inheritance, polymorphism, and interface implementation."

## Technologies Used

### Backend
- **Java 17+**: Core programming language
- **Spring Boot 3.x**: REST API framework
- **Spring WebSocket**: Real-time communication
- **Maven/Gradle**: Build tools

### Frontend
- **Next.js 16**: React framework with App Router
- **TypeScript**: Type-safe JavaScript
- **Tailwind CSS v4**: Utility-first styling
- **shadcn/ui**: High-quality component library
- **Recharts**: Data visualization
- **Lucide React**: Icon library
- **date-fns**: Date formatting

## Key Implementation Highlights

### Java Backend Highlights

1. **Abstract Classes and Inheritance**
\`\`\`java
public abstract class SmartDevice {
    // Common properties
    protected String id, name, type;
    protected boolean online, active;
    
    // Abstract methods - must be implemented
    public abstract void turnOn();
    public abstract void turnOff();
    public abstract String getStatus();
}
\`\`\`

2. **Interface Implementation**
\`\`\`java
public class Light extends SmartDevice 
    implements Controllable, EnergyConsumer {
    
    @Override
    public void control(String command, Object value) {
        // Device-specific control logic
    }
    
    @Override
    public double getEnergyConsumption() {
        return active ? (wattage * brightness / 100.0) : 0;
    }
}
\`\`\`

3. **Custom Exceptions**
\`\`\`java
public class DeviceNotFoundException extends Exception {
    public DeviceNotFoundException(String message) {
        super(message);
    }
}
\`\`\`

4. **Collections and Streams**
\`\`\`java
public List<SmartDevice> getActiveDevices() {
    return devices.stream()
        .filter(SmartDevice::isActive)
        .collect(Collectors.toList());
}
\`\`\`

### Frontend Highlights

1. **Real-Time WebSocket Integration**
\`\`\`typescript
useEffect(() => {
  const ws = createWebSocketConnection((data) => {
    if (data.type === 'automation_triggered') {
      toast({ title: 'Automation Triggered' })
    }
  })
  return () => ws.disconnect()
}, [])
\`\`\`

2. **Energy Visualization with Recharts**
\`\`\`tsx
<ResponsiveContainer width="100%" height={300}>
  <PieChart>
    <Pie data={energyByRoom} dataKey="value" />
  </PieChart>
</ResponsiveContainer>
\`\`\`

3. **Scene Activation**
\`\`\`typescript
const activateScene = async (scene: Scene) => {
  await api.activateScene(scene.id)
  toast({ title: `${scene.name} Activated` })
}
\`\`\`

## Future Enhancements

1. **Voice Command Support**: Parse natural language commands
2. **Machine Learning**: Predictive automation based on usage patterns
3. **Mobile App**: React Native companion app
4. **Cloud Integration**: AWS/Azure IoT Hub integration
5. **Multi-User Support**: User accounts and permissions
6. **Advanced Scheduling**: Calendar view with drag-and-drop
7. **Device Groups**: Control multiple devices as one unit
8. **Geofencing**: Location-based automation

## Team Information

- **Team Size**: 5 students
- **Project Duration**: December 2025
- **Technologies**: Java, Spring Boot, Next.js, TypeScript, WebSocket

## License

Academic project for Object-Oriented Programming course.

---

Built with ❤️ using Java and Next.js
