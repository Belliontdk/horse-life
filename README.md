--[[ UNIVERSAL ESP PARA HORSE LIFE (Raridade/Cor/Especie)
     Mostra uma tag colorida acima de cada cavalo/humanoide com espécie/raridade.
     Personalize as cores e nomes conforme o jogo.
--]]

local Players = game:GetService("Players")
local localPlayer = Players.LocalPlayer

-- Tabela de cores para cada raridade/espécie (adicione conforme necessário)
local rarityColors = {
    ["Common"]     = Color3.fromRGB(180, 180, 180),
    ["Uncommon"]   = Color3.fromRGB(100, 255, 100),
    ["Rare"]       = Color3.fromRGB(0, 128, 255),
    ["Epic"]       = Color3.fromRGB(175, 0, 255),
    ["Legendary"]  = Color3.fromRGB(255, 170, 0),
    ["Mythic"]     = Color3.fromRGB(255, 0, 0),
    ["Unicorn"]    = Color3.fromRGB(255, 105, 180),
    ["Pegasus"]    = Color3.fromRGB(255, 255, 255),
    ["Zebra"]      = Color3.fromRGB(220, 220, 220),
    ["Donkey"]     = Color3.fromRGB(130, 90, 60),
    ["Horse"]      = Color3.fromRGB(120, 70, 30),
}

-- Função para achar raridade/espécie no model do cavalo/humanoid
function getRarityAndSpecies(model)
    local rarity, species = "Unknown", "Unknown"
    -- Checa atributos comuns (você pode adicionar mais)
    if model:FindFirstChild("Rarity") and model.Rarity:IsA("StringValue") then
        rarity = model.Rarity.Value
    elseif model:FindFirstChild("Rarity") and model:GetAttribute("Rarity") then
        rarity = model:GetAttribute("Rarity")
    end
    if model:FindFirstChild("Species") and model.Species:IsA("StringValue") then
        species = model.Species.Value
    elseif model:FindFirstChild("Species") and model:GetAttribute("Species") then
        species = model:GetAttribute("Species")
    elseif model:FindFirstChild("BreedName") and model.BreedName:IsA("StringValue") then
        species = model.BreedName.Value
    end
    return rarity, species
end

-- Função para criar ESP (BillboardGui) com cor da raridade/espécie
function createESP(part, name, rarity, species)
    if part:FindFirstChild("ESP") then return end

    local bill = Instance.new("BillboardGui")
    bill.Name = "ESP"
    bill.AlwaysOnTop = true
    bill.Size = UDim2.new(0, 150, 0, 32)
    bill.Adornee = part
    bill.StudsOffset = Vector3.new(0, 4, 0)

    local label = Instance.new("TextLabel")
    label.Parent = bill
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = string.format("%s [%s]", species, rarity)
    label.TextColor3 = rarityColors[rarity] or Color3.fromRGB(255, 255, 255)
    label.TextStrokeTransparency = 0.5
    label.Font = Enum.Font.SourceSansBold
    label.TextScaled = true

    bill.Parent = part
end

-- Função para adicionar ESP a todos os Humanoids/Horses
function scanForHumanoids()
    for _, model in ipairs(workspace:GetDescendants()) do
        if model:IsA("Model") and model:FindFirstChild("Humanoid") and model:FindFirstChild("Head") then
            if model ~= localPlayer.Character then
                local rarity, species = getRarityAndSpecies(model)
                createESP(model.Head, model.Name, rarity, species)
            end
        end
    end
end

-- Adiciona ESP para novos Humanoids/Horses
workspace.DescendantAdded:Connect(function(obj)
    if obj:IsA("Humanoid") then
        local model = obj.Parent
        if model and model:FindFirstChild("Head") and model ~= localPlayer.Character then
            task.wait(0.1)
            local rarity, species = getRarityAndSpecies(model)
            createESP(model.Head, model.Name, rarity, species)
        end
    end
end)

-- Atualização periódica
while true do
    pcall(scanForHumanoids)
    task.wait(3)
end
