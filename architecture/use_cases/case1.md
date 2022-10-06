# Use Case 1
Verifies the impedances of the power rails before programming the UUT, then reads a tension.

The order of execution must be:
1. Verify the impedances
2. Program the UUT
3. Read the tension

The impedances can be executed out of order.

## Expected Output
```json
{
    // information about frasy, versions, serial nubmers, etc...
    "Impedances":{
        "Result": "PASS",
        "Tests": [
            {
                "Logic": {
                    "ToBeNear": {
                        "Target": 1000000,
                        "AllowedVariation": "10%",
                    }
                },
                "Parameters": {
                    "Point": "VCC",
                    "Expected": 1000000,
                    "Range": "1M"
                },
                "Result": "PASS",
                "Value": 1000000,
            },
            {
                "Logic": {
                    "ToBeNear": {
                        "Target": 100000,
                        "AllowedVariation": "10%",
                    }
                },
                "Parameters": {
                    "Point": "VCCB",
                    "Expected": 100000,
                    "Range": "100k"
                },
                "Result": "PASS",
                "Value": 100000,
            },
            {
                "Logic": {
                    "ToBeNear": {
                        "Target": 100000,
                        "AllowedVariation": "10%",
                    }
                },
                "Parameters": {
                    "Point": "VBAT",
                    "Expected": 10000000,
                    "Range": "1M"
                },
                "Result": "PASS",
                "Value": 10000000,
            }
        ]
    },
    "Program UUT": {
        "Logic": "ToBeTrue",
        "Requires": [
            {
                "Test": {
                    "Name": "Impedances",
                    "Condition": "ToPass"
                }
            }
        ],
        "Result": "PASS",
        "Value": true
    },
    "Read Tension": {
        "Logic": {
            "ToBeNear": {
                "Target": 1.0,
                "AllowedVariation": "10%"
            }
        },
        "Requires": [
            {
                "Test": {
                    "Name": "Impedance",
                    "Condition": "ToPass"
                }
            },
            {
                "Test": {
                    "Name": "Program UUT",
                    "Condition": "ToBeCompleted"
                }
            }
        ],
        "Result": "PASS",
        "Value": 1.0
    }
}
```

## sequence.lua
This file contains the description of the conditions that needs to be met by the board for a PASS status.
```lua

local Testbench = require "testbench.lua"

Sequence("Test Sequence", function(map, testInfo)
    Test("Impedances", function(params)
        local impedance = Testbench.GetImpedance(params)
        -- Allow 10% of deviation, injecting 1V.
        Expect(impedance).ToBeNear(params.Expected, 0.10)
    end, {
        -- Expects impedance VCC-GND to be ~1M.
        -- Expects impedance VCCB-GND to be ~100k.
        -- Expects impedance VBAT-GND to be ~10M.
        {
            {
                Name = "R1",
                Point = map.R1,
                InputVoltage = 1.1,
                Expected = 1000,
                Tolerance = 0.10,
                Range = "1k",
                SettlingTime = 0.1,
                Guards = {TP3, TP6}
            }, {
                Name = "R2",
                ImpP = TP2,
                ImpN = TP6,
                InputVoltage = 0.2,
                Expected = 1000000,
                Tolerance = 0.05,
                Range = "1M",
                SettlingTime = 0.1,
                Guards = {TP4, TP9}
            }
        }

    }):Requires(Test():DoFirst())

    Test("Program UUT", function()
        local result = Testbench.ProgramUUT()
        Expect(result).ToBeTrue()
    end):Requires(Test("Impedances").ToPass(), State.Power.IsOn())

    Test("Read Tension", function()
        local tension = Testbench.GetTension("TP1")
        -- Expects 1V +/- 1%.
        Expect(tension).ToBeNear(1.0, 0.01)
    end):Requires(Test("Impedances"):ToPass(),
                  Test("Program UUT"):ToBeCompleted())

    Test("R1", function() end)
end)
```

## testbench.lua
This file contains the functions that are specific for the test bench, interfacing with the HAL. It also contains the mapping of abstract, project-specific signals to their real-life counterpart.

```lua
local testbench = {}

local Signals = require "signal.lua"
local Commands = require "commands.lua"

local Mapping = {
    VCC = {DaughterboardId = 0, SignalId = Signals.U1_A0},
    VCCB = {DaughterboardId = 0, SignalId = Signals.U1_A1},
    VBAT = {DaughterboardId = 0, SignalId = Signals.U1_A2}
}

local Ranges = {
    ["100"] = 0,
    ["5k"] = 1,
    ["100k"] = 2,
    ["1M"] = 3
}

function testbench.GetImpedance(point, range, injectedTension)
    local signal = Mapping[point]
    if signal == nil then error("Invalid point!") end
    local rangeId = Ranges[range]
    if rangeId == nil then error("Invalid range!") end

    return Commands.GetImpedance(
                                 signal, -- Injection point.
                                 injectedTension,
                                 0,      -- Signal frequency.
                                 "DC",   -- Signal shape (DC, sine, triangle, sawtooth, square).
                                 signal, -- Reading point.
                                 rangeId -- Range of resistance to use (100 Ohms, 5 kilohms, 100 kilohms or 1 megohms).
                                )
end

return testbench
```

## commands.lua
This file contains the generic, all-purpose functions offered by the daughter board.

```lua
local commands = {}

function commands.GetImpedance(inPoint, tension, frequency, shape, outPoint, range)
    -- Get samples to take from the frequency.
    local samplesToTake = shape == "DC" and 5 or ComputeSamplesToTakeForCylces(frequency, 4)
    
    local orders = HAL.NewOrderList()
        :AddParameter(tension, "tension")       -- Adds "tension" as a parameter. The value of tension will be forwarded to the `Then` function.
        :AddParameter(frequency, "frequency")   -- Adds "frequency" as a parameter.

    -- First inject the tension on the test point.
    orders:AddOrder(HAL.NewOrder(HAL.Generator)
                        :SelectPoint(signal)        -- Select the injection point.
                        :SetFrequency(frequency)    -- Signal's frequency.
                        :SetTension(tension)        -- Signal's tension.
                        :SetShape(shape)            -- Signal's shape.
                        :SetRange(rangeId)          -- Resistor range to use.
                    )

    -- Then measure the output signal.
    orders:AddOrder(HAL.NewOrder(HAL.DVM)
                        :SelectPoint(signal)        -- Select the mesuring point.
                        :SetSamplingFrequency(32000) -- Sample at 32ksps.
                        :SyncWith(HAL.Generator)    -- Synchronize acquisition with the generator.
                        :TakeSamples(samplesToTake)
                        :AddParameter(range, "range")        -- Pass range with the key "range" to OnGetResult
                        :PassResultThrough("raw")   -- Pass the measured value to `OnGetResult` through the "raw" key.
                        :OnGetResult(function(values) return ScaleToRange(values["raw"], values["range"]) end)
                    ):PassResultThrough("measured")   -- Pass the value of the order (fetched by calling its `OnGetResult` function) to the list's `OnGetResult`.

    orders:OnGetResult(function(values)
        return AFunctionThatCalculatesTheImpedance(values["measured"], values["tension"], values["frequency"])
    end)

    -- Send the list of order.
    return HAL.SendOrderList(orders)
end

return commands
```



