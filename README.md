local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local Title = Instance.new("TextLabel")

ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

Frame.Parent = ScreenGui
Frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Frame.Position = UDim2.new(0.35, 0, 0.25, 0)
Frame.Size = UDim2.new(0, 350, 0, 300)
Frame.Active = true
Frame.Draggable = true

Title.Parent = Frame
Title.Text = "🔥 Fluxo Hub 🔥"
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Title.TextColor3 = Color3.fromRGB(255,255,255)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 22

-- Função para criar botões
local function criarBotao(texto, posY, func)
    local botao = Instance.new("TextButton")
    botao.Parent = Frame
    botao.Text = texto
    botao.Size = UDim2.new(0.9, 0, 0, 40)
    botao.Position = UDim2.new(0.05, 0, 0, posY)
    botao.BackgroundColor3 = Color3.fromRGB(60,60,60)
    botao.TextColor3 = Color3.fromRGB(255,255,255)
    botao.Font = Enum.Font.SourceSansBold
    botao.TextSize = 18
    
    botao.MouseButton1Click:Connect(func)
end

-- Botão 1 - Velocidade
criarBotao("⚡ Velocidade Rápida", 60, function()
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = 50
end)

-- Botão 2 - Pulo Alto
criarBotao("🚀 Pulo Alto", 120, function()
    game.Players.LocalPlayer.Character.Humanoid.JumpPower = 120
end)

-- Botão 3 - Resetar Status
criarBotao("🔄 Resetar", 180, function()
    local humanoid = game.Players.LocalPlayer.Character.Humanoid
    humanoid.WalkSpeed = 16
    humanoid.JumpPower = 50
end)

-- Botão 4 - Fechar Hub
criarBotao("❌ Fechar Hub", 240, function()
    ScreenGui:Destroy()
end)
